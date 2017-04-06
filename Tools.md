### Front-end

For the frontend we use javascript and bootstrap. Javascript, JS, is a high-level programming language which is one of the core components of modern web development. It is typically used as a scripting languages for building websites. Bootstrap is a front-end framework for HTML, CSS and JS used to build web applications. 

The idea behind the website is to show news from different countries and news organizations in one place. The website displays five main pages for the user to see. The first page or splash essentially is the face of the website and explains what information the site holds. This page will have a search bar in the upcoming phases which will allow the user to directly search for a specific article, news organization, or country. The other three pages are core pages to the functionality of the website. Articles, news organizations and countries displays all the respective items. For example, the countries page displays a list of countries and associated data retrieved from the API. This is similar for the other two pages as well. These tables are sortable and all the user to pick a certain row to read further information. For instance, by selecting a particular article the user would be directed to static article html page which displays all the information for the article in addition to links to countries and/or news organizations it is associated with. Again, this is the same idea for the same pages. Lastly, we have an about page which gives information about everyone working on the website so the rest of the team. 

### Back-end
**Flask**

We used Flask for our backend needs. Flask is a micro-framework, which means that it has little to no dependencies to external libraries, and that the framework is light. We specifically used flask to access our data and send it to our website server.

**Reverse-Proxy Server**

Since it’s not recommended to run Flask directly on Port 80, the AWS instance is running an Nginx server that just forwards all requests to the Flask process.


**Flask Endpoints**

 There are three main endpoints, /organizations/<id>, /countries/<id>, and /articles/<id>. Each endpoint returns the appropriate HTML page with all of the data filled in. If no ID is provided, the main model page with a table of all of the instances of that model is shown. The data is currently statically written in its own module, which each endpoint uses to resolve the data and any relationships it has.
 

**Flask Blueprints**

 Blueprints in Flask offers a way to simplify building web applications by breaking the application up into different reusable components. We were able to use blueprints in order to modularize behavior for certain web pages, such as the articles or organizations page. Doing so allows us to define the behavior in one place while also allowing us to reuse the blueprint for several different pages.


**Models**

The models are defined using SQLAlchemy. Each of the three models has either a many-to-many or many-to-one relationship with the other two models. To keep the models de-coupled from the Flask application, the models are imported by the main application module and initialized for that instance of the app.


**Getting the article data**

To get the articles, we were able to use newsapi.org which is the API for google news. It contains many sources and it can determine what the top news articles are at any particular moment. We also used this api because it not only contained the articles, but it also offered a wide range of information on the news sources and it was available to us in one place. To pull the data concerning articles, we used the urllib Python library in order to make HTML requests to the API. Then to store the retrieved data, we used Python’s pickle library to store the data in pickle files.

**Getting the organization data**

In order to get the news organizations, we used the Google News API news.api.org. More specifically, we made a GET request to the url: https://newsapi.org/v1/sources. This returns a JSON object containing all news sources available on Google News. We had to pull data concerning the new organizations first, because pulling data for the articles required the user to specify a particular source in the GET request. Additionally we needed to correct the 'country' field in the returned JSON object, because the JSON object returned represents countries in their ISO 3166-1 code. Correcting this now will save us time in the future. In order to make the GET requests to the API, we used the urllib Python library. After pulling the data and obtaining a JSON object, we store the data in a pickle file for later use in populating the database.

**Getting the country data**

To get the countries that are mentioned in the article, we parsed through the description and looked for instances where a country name appeared, referencing the list of countries that we retrieved from the restcountries API. To pull the data concerning articles, we used the urllib Python library in order to make HTML requests to the API. Then to store the retrieved data, we used Python’s pickle library to store the data in pickle files.

#### DB Models
The models are defined using SQLAlchemy. For each model, there are two different serialization schemas using `marshmallow`, a python serialization library. So for example the Organization model...

```python
class Organization(db.Model):
    """
    News organization model

    name Name of the organization
    description Description of the organization
    url Url to the organization's website
    logoUrl Url to the organization's logo
    articles List of articles belonging to this organization
    country Country this organization normally reports on
    """
    __tablename__ = 'organization'
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String)
    description = db.Column(db.String)
    url = db.Column(db.String)
    logoUrl = db.Column(db.String)

    articles = db.relationship('Article', back_populates='organization')
    country_id = db.Column(db.Integer, db.ForeignKey('country.id'))
    country = db.relationship('Country', back_populates='organizations')
```

has these two schemas.

```python
class OrganizationSchemaNested(ma.Schema):
    #articles = fields.Nested('ArticleSchema', many=True, only=('id', 'title'))
    country = fields.Nested('CountrySchema', only=('id', 'name'))
    class Meta:
        fields = ('id', 'name', 'description', 'url', 'logoUrl', 'country')

class OrganizationSchema(ma.Schema):
    class Meta:
        fields = ('id', 'name', 'description', 'url', 'logoUrl')
```

The `OrganizationSchemaNested` schema is used for serializing a single instance of an Organization, including information about its articles and country. The `OrganizationSchema` is used for serializing a list of Organizations, where also serializing the articles and country information would seriously hurt the performance. Each of the three models has similar schemas for serialization.

The DB data store determines which one to use depending on if an ID was supplied or not.
```python
class OrganizationStore(DBStore):
    def get(self, id=None, **args):
        if(id):
            schema = OrganizationSchemaNested
        else:
            schema = OrganizationSchema
        return super().get(Organization, schema, id, **args)
```