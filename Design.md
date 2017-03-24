We designed our API to allow users to easily access all data concerning articles, news 
organizations, and countries. Our API is documented with Apiary and will be 
implemented in future phases of the project. By then we hope to extend the 
functionality of our API in order to allow users to query the data available.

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
                "numArticles": "1",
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
                    }
                ]
            }
        ]

### To get all news organizations:

GET http://newsr.me/api/organizations/

Example Response:  
200  
HEADERS  
Content-Type:application/json  
BODY

        [
            {
                "numOrganizations": "1",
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
                    }
                ]
            }
        ]

### To get all countries:

GET http://newsr.me/api/countries/

Example Response:  
200  
HEADERS  
Content-Type:application/json  
BODY

        [
            {
                "numCountries": "1",
                "countries": [
                     {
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