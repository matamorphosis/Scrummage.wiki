This is a list of plugins that have had a noticeable change between their initial deployment and the current version of Scrummage. There are several reasons this could happen such as the third-party site adding new restrictions to their content like requiring an API key, or a library no longer being supported.

# Have I Been Pwned Search
When Scrummage was initially developed, the popular data breach site [haveibeenpwned.com](https://haveibeenpwned.com/) didn't require an API key to use its API; however, shortly after being developed the site now requires users to purchase an API key. So the plugin was upgraded and now is in its second version. Once an API key has been provided the following details need to be filled out in the config.json file:

```json
"haveibeenpwned": {
  "api_key": "KEY GOES HERE"
},
```

# Instagram Search
The Instagram plugin used by Scrummage originally used the [instagram_explore](https://pypi.org/project/instagram-explore/) python library; however, in early 2021 this started to prove problematic. After further investigation the error persisted due to a change in the Instagram platform, so the plugin was upgraded to version 2 and the [Instagramy](https://pypi.org/project/instagramy/) library is now used instead.  

The main difference with this is the available searches within this plugin. Users of the Scrummage platform can continue to search based on username or a hashtag; however, media tags and location are no longer supported. Posts can be searched directly in version 2. This change was necessary and progress isn't always about growing functionality. The Scrummage platform has always prioritised quality over quantity.

**November 2021 Update:** Due to changes made by Meta, Instagram is unable to be searched using the instagramy plugin. This is a known issue, and investigation is underway.

# Torrent Search
This plugin was unavailable between mid-2020 and mid-2021 due to the API that was initially used being down and there being no decent alternatives. In late 2021 the unofficial [py1337x](https://pypi.org/project/Py1337x/) library was used to restore functionality, evolving the plugin to its second version.