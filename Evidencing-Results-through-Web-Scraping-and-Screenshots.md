# Web Scraping in Scrummage and Associated Risk
_Please note there is absolutely no warranty for this software, developers cannot be held accountable for any issues or risks that arise out of using this application. While methods are taken to help this process, this responsibility falls upon the user._

## **Overview:**  
Web scraping usually refers to the process of recursively copying web pages within a web application locally. This provides a local copy of the client-side code at the time of creation, which can be useful as evidence for findings. In Scrummage this is a little different, where results are linked to a single web page and not a whole web application; therefore, web scraping is limited to the single, affected web page. This presents a challenge as many of these web pages use relative links, meaning they won't render properly in a browser when hosted elsewhere. Scrummage handles this by providing a function that automatically converts all relative links to absolute links, referencing the live host. (Example `src="/js/javascript.min.js"` becomes `src="https://findingdomain.com/js/javascript.min.js"`). These files are stored as `.html` files and can be opened from each result page whose plugin supports this feature. (The Red Paper Icon). This function is referred to as the link reassociation function in this wiki page.

## **Security and Risk:**  
This functionality comes with an associated risk that when a user opens a scraped page on a web server, it will automatically load any linked JavaScript files. As a general rule of thumb, these pages are scraped so that users can **view** their contents, not interact with the page _in any way_. However, after version `2.7` of Scrummage, functionality was introduced to help organisations mitigate risk caused by such scraped web pages. This can be achieved by setting the `"risk_level"` attribute within the `"web_scraping"` section in the `config.json` file. Which looks like:
```
"web_scraping": {
    "automated_screenshots: false,
    "risk_level": 3
}
```

The risk levels are as follows:
| Risk Level | Explanation  |
|------------|--------------|
| 0 | This option does not prevent the scraping of web pages, but it prevents **all** users from accessing scraped pages from within the web application |
| 1 | Allows users to access only the original scraped page, where the link reassociation function is disabled for any page created while this risk level is set |
| 2 | Permits the link reassociation function for all plugins, except plugins that return scraped web pages considered to be high-risk, this includes domain spoof and phishing site detection plugins. **This is the default option when Scrummage is installed** |
| 3 | This option permits the link reassociation function for all plugins with no restrictions |

The below response is provided when a user tries to access a scraped page when the `risk_level` is set to `0`:
![Restricted](https://github.com/matamorphosis/Scrummage/blob/master/installation/images_dark_theme/Restricted.png)

_There is no option to disable this functionality altogether as it is an essential part of creating a result for all plugins in Scrummage._

## **Automated Screenshots:**
Since its origin, Scrummage has always incorporated screenshot functionality where the user is able to manually generate a screenshot for a result by navigating to the details of a result and clicking "Generate". Since version `3.2` of Scrummage an option to automatically generate screenshots was added. This benefits users who are concerned about the associated web page changing after the result is created as the screenshot is taken moments after the result is created. The con of this is plugins take much longer to complete as each screenshot takes 5-10 seconds to be generated. So for several results this delay is multiplied and can increase run time by several minutes. This automated functionality can be enabled by setting the `"automated_screenshots"` attribute in the `config.json` file to the value of `true`:

```
"web_scraping": {
    "automated_screenshots: true,
    "risk_level": 3
}
```

In version `3.5`, multiple screenshots were introduced, meaning even with the feature turned on, users can request an updated screenshot through the result details window for each result at a later date.