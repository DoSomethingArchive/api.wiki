This page will contain notes specific for use by the Let's Do This mobile apps.
- https://github.com/DoSomething/LetsDoThis-Android
- https://github.com/DoSomething/LetsDoThis-iOS


##### Getting Taxonomy Term Display Names

https://github.com/DoSomething/phoenix/wiki/API#retrieve-individual-term

Display names for taxonomy terms can be retrieved from Phoenix. The `name` property in the response is what you'll display as the term's title.

```
GET https://www.dosomething.org/api/v1/taxonomy_term/:term_id.json
```

**Example:**
```
GET https://www.dosomething.org/api/v1/taxonomy_term/1300.json
```


## Secret Values

Values for API keys and Facebook App secrets are documented in this private repo: https://github.com/DoSomething/ServerConfig/wiki/3.0-Mobile-app:-Let's-Do-This