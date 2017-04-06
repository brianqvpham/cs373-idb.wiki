The unit tests are written to test the functionality of the website. The purpose is to make sure the correct information is retrieved and displayed properly. We have written tests to properly test each pillar or model of the website. Specifically these tests are written for the individual news organization, article, and country. These are some sample tests for each model:

```
def test_organization_2(self):
        s = Organization(name='Organization1')
        db.session.add(s)
        self.assertEqual(len(Organization.query.all()), 1)
```

```
def test_article_2(self):
        a = Article(title='Article1')
        db.session.add(a)
        self.assertEqual(len(Article.query.all()), 1)
```

```
def test_country_2(self):
        c = Country(name='Country1')
        db.session.add(c)
        self.assertEqual(len(Country.query.all()), 1)
```