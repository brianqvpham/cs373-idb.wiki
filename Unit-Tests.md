The unit tests are written to test the functionality of the website. The purpose is to make sure the correct information is retrieved and displayed properly.

```
def test_organization_2(self):
        s = Organization(name='Organization1')
        db.session.add(s)
        self.assertEqual(len(Organization.query.all()), 1)
```