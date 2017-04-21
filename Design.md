# API
We designed our API to allow users to easily access all data concerning articles, news 
organizations, and countries. There are six endpoints for accessing the three resources, with each resource having one for accessing all of the instances of that resource, and one for accessing a single instance. 

So for example, if you requested `/articles/1`, you would get something like this.

```
{
  "id": "1",
  "title": "how to knit",
  "description": "learn how to knit",
  "source": { "id": "1" }
  "countries": [ {"id": "1"} ]
}
```

## Examples

### To get all articles:

GET http://newsr.me/api/articles/

Example Response:  
200  
HEADERS  
Content-Type:application/json  
BODY

        [
            {
                "numArticles": "3",
                "articles": [
                    {
                        "id": "cnn1",
                        "source": "cnn",
                        "country": "us",
                        "author": "Pamela Brown, Evan Perez and Shimon Prokupecz, CNN",
                        "title": "US Officials: Info suggests Trump associates may have coordinated with Russians",
                        "description": "The FBI has information that indicates associates of President Donald Trump communicated with suspected Russian operatives to possibly coordinate the release of information damaging to Hillary Clinton's campaign, US officials told CNN.",
                        "url": "http://us.cnn.com/2017/03/22/politics/us-officials-info-suggests-trump-associates-may-have-coordinated-with-russians/index.html",
                        "imageUrl": "http://i2.cdn.cnn.com/cnnnext/dam/assets/170320125707-05-comey-hearing-0320-super-tease.jpg",
                        "publishDate": "2017-03-23T00:40:04Z",
                        "sourceID": "cnn"
                    }, {
                        "id": "engadget1",
                        "source": "engadget",
                        "country": "us",
                        "author": "Jon Fingas",
                        "title": "Apple acquisition hints at deep automation in iOS",
                        "description": "Workflow can perform many tasks with a single tap.",
                        "url": "https://www.engadget.com/2017/03/22/apple-acquires-workflow/",
                        "imageUrl": "https://o.aolcdn.com/images/dims?thumbnail=1200%2C630&quality=80&image_uri=https%3A%2F%2Fs.aolcdn.com%2Fhss%2Fstorage%2Fmidas%2Fed04c4fa3fb986aa7e04741db428c222%2F205082311%2Fworkflow-ios.jpg&client=cbc79c14efcebee57402&signature=cec5d4b9bedd09bcf758410a3ea0827f69f962cb",
                        "publishDate": "2017-03-23T03:03:00Z",
                        "sourceID": "engadget"
                    }, {
                        "id": "polygon1",
                        "source": "polygon",
                        "country": "us",
                        "author": "Samit Sarkar",
                        "title": "Red Dead Redemption being brought to PC — inside Grand Theft Auto 5",
                        "description": "Good luck with the horses",
                        "url": "http://www.polygon.com/2017/3/22/15027984/red-dead-redemption-v-pc-mod-grand-theft-auto",
                        "imageUrl": "https://cdn0.vox-cdn.com/thumbor/G_ty6b63aIznZqUEfPfVMxXbBs8=/312x0:1919x904/1600x900/cdn0.vox-cdn.com/uploads/chorus_image/image/53841733/red_dead_redemption_v_screenshot_1919.0.jpg",
                        "publishDate": "2017-03-22T22:00:02Z",
                        "sourceID": "polygon"
                    }
                ]
            }
        ]

### To get a specific article:

GET http://newsr.me/api/articles/{article_id}

Example Response:  
200  
HEADERS  
Content-Type:application/json  
BODY

    {
      "id": "1",
      "title": "how to knit",
      "description": "learn how to knit",
      "source": { "id": "1" }
      "countries": [ {"id": "1"} ]
    }

### To get all news organizations:

GET http://newsr.me/api/organizations/

Example Response:  
200  
HEADERS  
Content-Type:application/json  
BODY

        [
            {
                "numOrganizations": "3",
                "organizations": [
                    {
                        "id": "cnn",
                        "country": "us",
                        "articles": ["cnn1"],
                        "name": "CNN",
                        "description": "View the latest news and breaking news today for U.S., world, weather, entertainment, politics and health at CNN",
                        "url": "http://us.cnn.com",
                        "logoUrl": "http://i.newsapi.org/cnn-l.png",
                        "countryID": "us"
                    }, {
                        "id": "engadget",
                        "country": "us",
                        "articles": ["engadget1"],
                        "name": "Engadget",
                        "description": "Engadget is a web magazine with obsessive daily coverage of everything new in gadgets and consumer electronics.",
                        "url": "https://www.engadget.com",
                        "logoUrl": "http://i.newsapi.org/engadget-l.png",
                        "countryID": "us"
                    }, {
                        "id": "polygon",
                        "country": "us",
                        "articles": ["polygon1"],
                        "name": "Polygon",
                        "description": "Polygon is a gaming website in partnership with Vox Media. Our culture focused site covers games, their creators, the fans, trending stories and entertainment news.",
                        "url": "http://www.polygon.com",
                        "logoUrl": "http://i.newsapi.org/polygon-l.png",
                        "countryID": "us"
                    }
                ]
            }
        ]

### To get a specific news organization:

GET http://newsr.me/api/organizations/{org_id}

Example Response:  
200  
HEADERS  
Content-Type:application/json  
BODY

    {
            
        "id": "cnn",
        "country": {
            "id": "sldk83"
        },
        "articles": [
            {
                "id": "49s9xk3"
            }
        ],
        "name": "CNN",
        "description": "View the latest news and breaking news today for U.S., world, weather, entertainment,
                        politics and health at CNN",
        "url": "http://us.cnn.com",
        "logoUrl": "http://i.newsapi.org/cnn-l.png"
            
    }


### To get all countries:

GET http://newsr.me/api/countries/

Example Response:  
200  
HEADERS  
Content-Type:application/json  
BODY

        [
            {
                "numCountries": "3",
                "countries": [
                    {
                        "id": "an",
                        "sources": [],
                        "articles": [],
                        "name":"Andorra",
                        "capital":"Andorra la Vella",
                        "region":"Europe",
                        "population": 78014,
                        "flagUrl": "https://restcountries.eu/data/and.svg"
                    }, {
                        "id": "ic",
                        "sources": [],
                        "articles": [],
                        "name":"Iceland",
                        "capital":"Reykjavík",
                        "region":"Europe",
                        "population":334300,
                        "flagUrl": "https://restcountries.eu/data/isl.svg"
                    }, {
                        "id": "us",
                        "sources": ["cnn", "endgadget", "polygon"],
                        "articles": ["cnn1", "engadget1", "polygon1"],
                        "name":"United States of America",
                        "capital":"Washington, D.C.",
                        "region":"Americas",
                        "population":323947000,
                        "flagUrl": "https://restcountries.eu/data/usa.svg"
                    }
                ]
            }
        ]

### To get a specific country:

GET http://newsr.me/api/countries/{country_id}

Example Response:  
200  
HEADERS  
Content-Type:application/json  
BODY

    {
        "id": "an",
        "sources": [
            {
                "id": "4sx49"
            }
        ],
        "articles": [],
        "name":"Andorra",
        "capital":"Andorra la Vella",
        "region":"Europe",
        "population": 78014,
        "flagUrl": "https://restcountries.eu/data/and.svg"
    }

### To run the unit tests and get the results:

GET http://newsr.me/api/tests/

Example Response:  
200  
HEADERS  
Content-Type:application/json  
BODY

    {
        "test_results": "............... ------------------------------------------------------------------
        ---- Ran 15 tests in 0.082s OK"
    }

# Data
Since we had to develop the API at the same time as someone else was working on getting the database populated, we needed a way to access the collected data without the database. Our solution for this was to save all of our collected data to a .pickle file and use that in the mean time. The problem with this is that once the database is ready, we would have to go re-write all of the API functions to access the database instead of the .pickle data. 

To fix this, we implemented a `store` module that exports a common API no matter what the storage of the data is. So for example, to get an instance of an article you would do

```python
# some API file
from store import store

article = store.Article().get(1)
```

The functions that use this store object don't have to know anything about how the data is stored, which will allow us to swap out the .pickle storage for the database more easily. When it comes time to do this, our `store.py` file will change from

```python
import stores.pickle as pickle
store = pickle
```

to

```python
import stores.pickle as pickle
import stores.aws as aws
store = aws
```

And, assuming the stores.aws module implements the same API as the pickle module, the API functions will work without any changes.

### DB Models
The models are defined using SQLAlchemy. We defined models for all three of our pillars, therefore creating a table for each pillar. Additionally, we added an association table for our many to many relationship between the Articles pillar and the Countries pillar. For each model, there are two different serialization schemas using `marshmallow`, a python serialization library. So for example the Organization model...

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

# Search
To access search from the web view, you can navigate to `/?query=word1+word2`, where word1 and word2 are words you want to query for. Your results will be displayed for each model with the AND results coming first, and then the OR results. 

To access search results from the api, go to `/api/search?query=word1+word2`. This will then return JSON in the form of

```json

        {
            "and": {
                "articles": [...articles that matched all query words],
                "countries": [...countries],
                "organizations": [...organizations]
            },
            "or": {
                "articles": [...articles that matched 1+ query words],
                "countries": [...countries],
                "organizations": [...organizations]
            }
        }
```

The search is done by defining a `search` method in the base class of our data store.

```python
    def search(self, Model, schema, andf, orf):
        ands = schema.dump(Model.query.filter(andf).limit(10).all()).data
        andIds = [x["id"] for x in ands]
        ors = schema.dump(Model.query.filter(orf).limit(10).all()).data
        ors = [x for x in ors if x["id"] not in andIds]
        return {
            "and": ands,
            "or": ors
        }
```

This method takes a Model, an encoding schema, and AND and OR filters to apply to the model. It will then query for the data, and remove any duplicates from the OR results that already appear in the AND results. Each model store then overloads this method, calling the super() method with correct parameters and filter functions. For example, the ArticleStore search method

```python
    def search(self, words):
        andf = or_(
                    and_((*[Article.title.ilike('%{}%'.format(x)) for x in words])),
                    and_((*[Article.description.ilike('%{}%'.format(x)) for x in words])),
                )

        orf = or_(
                    (*[Article.title.ilike('%{}%'.format(x)) for x in words]),
                    (*[Article.description.ilike('%{}%'.format(x)) for x in words]),
                )
        return super().search(Article, ArticleSchema(many=True), andf, orf)
```

Those filter functions say to select any Article's where either the title or description match the query words (using ilike instead of like for case insensitivity).