# General
Filtering is available on all common web pages in Scrummage to better extract data from the backend database. At most Scrummage only retrieves a maximum of 1000 results per table, and by default these are the 1000 most recent items from the table. This means that anything added over 1000 rows ago, will not be displayed by default. Filtering will extract the 1000 most recent items from the table with the filter applied. But with a specific-enough filter nothing goes missed.

Backend queries for all strings (not numbers) supplied in the filter request, use the PostgreSQL LIKE operator. This means if you provide a substring, such as just the date for a timestamp, the database will return records with any time on that day, compared to specifying a full timestamp, which only returns records at that minute on that day. This provides greater flexibility and a better user experience.

You will also note on all pages with tables that there is a box called "Quick Search". This provides you with the ability to quickly search through the loaded results; however, this is different to filtering as filtering controls the results that are loaded from the database.

All filters are accessible by low privileged users and administrator users alike, except for accounts, as low-privilege users lack the rights to view any details about other Scrummage accounts whatsoever.

# Tasks
The following options are available to filter results:
- Task ID
- Query
- Plugin
- Description
- Frequency
- Task Limit
- Status
- Created At
- Updated At

The following screenshot shows how this can be accessed on the /tasks endpoint:
![Filter](https://github.com/matamorphosis/Scrummage/blob/master/installation/images_dark_theme/Tasks_Filter.png?raw=true)

# Results
The following options are available to filter results:
- Result ID
- Task ID
- Title
- Plugin
- Status
- Domain
- Link
- Created At
- Updated At
- Result Type

# Events
The following options are available to filter results:
- Event ID
- Description
- Created At

# Users/Accounts (Only available to administrative users)
The following options are available to filter results:
- User ID
- Username
- Blocked
- Is Admin