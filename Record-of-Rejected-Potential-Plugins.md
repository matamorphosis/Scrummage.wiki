This wiki pages purport is to help users and developers understand why we don't include some third-party sites. At Scrummage we are constantly adding, reevaluating, upgrading, and on occasions decommissioning plugins. In the fast paced world of Cyber Security we can't afford to be stagnant. Even items on this list can be reevaluated if the rejected plugin resolves reason for its initial rejection.

Where possible, we integrate with third-party sites offered in other languages, just check out our Yandex, Vkontakte, OK and Naver plugins. But we need the ability to translate those sites to a language we can understand to be able to develop the plugins, which can often be achieved with browser extensions. However, sometimes sites make this process too complex/convoluted. So ultimately where possible we integrate with these third-parties.

Firstly, here is a list of common reasons why a third-party tool or API won't meet our requirements:
1. COST - Registration comes with a cost that is not easily affordable by individuals. (We only allow a select few APIs that have a cost remain as plugins)
2. COMPLEXITY (REGISTRATION) - Registration is complex and has requirements that are not simple to meet.
3. COMPLEXITY (INTEGRATION) - This is usually when the behaviour of the site, or the way it returns data makes it overly complicated to build a plugin for. Thus, our scoping has deemed that the pros don't outweigh the cons.
4. AVAILABILITY - The site/API lacks sufficient endpoints needed to extract useful data.
5. EFFICIENCY - Not a very common issue, but if the third party site has significant delays in returning the data.
6. REDUNDANCY - When an existing plugin provides sufficient pre-existing coverage that means adding the plugin adds no value and therefore is not needed.
7. INSUFFICIENT PURPOSE - When the end result of the site is not worth correlating, or the user won't get value from its integration with Scrummage.
8. OVER LOCALISED - When a site is too specific to a small geographic region, or requires a great amount of detailed information.
9. OVER SIMPLIFIED - When the results are from a pre-defined list, such as a predefined list of domains to check malicious activity for, in this case we'd want to be able to search for any domain.

|Third-Party Tool/API|Primary Reason(s) for Rejection|
|-|-|
|Facebook - Graph API|COMPLEXITY (REGISTRATION)|
|LinkedIn - Graph API|COMPLEXITY (REGISTRATION)|
|WikiLeaks|COMPLEXITY (INTEGRATION)|
|Plugins requiring TOR proxy|COMPLEXITY (INTEGRATION) and EFFICIENCY|
|HoneyDB|COST and REDUNDANCY (Twitter can be used to get the necessary data)|
|BitBucket|AVAILABILITY (WORKSPACE REQUIRED)|
|GitLab|COST|
|Google Maps|COST, other free map solutions often have INSUFFICIENT PURPOSE|
|Bing|COST|
|Censys|INSUFFICIENT PURPOSE and REDUNDANCY|
|Yahoo|COST|
|Orange Search Engine (France)|AVAILABILITY and COMPLEXITY (REGISTRATION)|
|SunCalc|INSUFFICIENT PURPOSE|
|[Court Listener](https://www.courtlistener.com/recap/)|OVER LOCALISED|
|PhishTank|OVER SIMPLIFIED|
|White/Yellow Pages|AVAILABILITY|
|Been Verified|AVAILABILITY|
|Ancestry|COST|
|Public Records (For the most part)|OVER LOCALISED|
|Baidu|OVER LOCALISED and AVAILABILITY|
|[Snopes](https://www.snopes.com/)|AVAILABILITY|
|TikTok|OVER LOCALISED and AVAILABILITY|
|Wayback Machine|OVER SIMPLIFIED and INSUFFICIENT PURPOSE|
|Global Terrorism Database|AVAILABILITY|