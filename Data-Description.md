**Data Description**

**Where did the data come from?**

Our data comes from YouGov and Forthright. We have three months' worth of global web browsing information provided by these organizations. Our contractor, Dr. Cardenal, has asked us to limit our scope to the USA to determine what leads people to untrustworthy sources of information.

**Know what's in the data?**
The data includes three months' worth of web tracking information, with the following details:

| Left Aligned | Center Aligned |
|:------------ |--------------:|
| Case/Personal ID        | Unique identifiers for individuals.         |
| Row 2        | Data 3         | 
| Row 3        | Data 5         |


- **Case/Personal ID**: Unique identifiers for individuals.
- **Region**: Geographical location of users.
- **Start/End Time on Site**: Duration of site visits.
- **Site Names**: Names of websites visited.
- **Age/Gender**: Demographic information of users.
- **Domain**: Company name associated with the site (e.g., NBC.com -> domain name: NBC).
- **Property Names**: Umbrella terms referring to the site.
- **Provided Category**: Type of source, mostly news.
- **Ref Media**: Form of advertising or referral media that directed users to the site.

**Why is this data important to us and our project?**

This data is crucial for understanding how people end up on untrustworthy websites. It allows us to examine the search engines used, the subsequent clicks, the time spent on these sites, and whether the sites are considered reliable or not. Additionally, we can analyze users' political views and their potential influence on the type of media consumed. This analysis is essential to identifying patterns and factors that lead to the consumption of false information.

**What kind of data is it?**

The dataset includes numerical data, strings, numbers, and dates.

**What is the unit of observation in each dataset?**

The unit of observation is each person, identified by a Case ID.

**What in this dataset is important to your project?**

**YouGov:**
- **App Usage**: Person_id, device, app_name, app_category, start_time, page_duration, and iso2.
- **Sites**: Value (site name), type (categorizing the site into different genres such as media, referrals, social media, etc.), and iso (country).
- **Surveys**: caseid, gender, start/end time, person id, age.
- **Webtracking**: Person_id, device, domain, subdomain, start_time, page_duration, and iso2. Important for identifying sites people landed on and how long they spent on them.

**Forthright:**
- **Webtracking**: session_id, visit_id, device_id, device, member_id, site_id & site_name, domain, property_id, property_name, property_visit_id, url, provided_category, start_time_local & start_time_utc, end_time_local & end_time_utc, duration_ms & duration_seconds, type (website or app), ref_media, other (social media).

**Predetermined News Visits:**
- **Site_name**: The URL of the site.
- **Domain**: Provider of the website (e.g., nytimes, ted, foxnews).
- **Property_name**: Name (e.g., BBC, New York Times, Fox News).
- **Provided_category**: Category of the site (all entries labeled as news).
- **Ref_media**: Labeled as media, referrals, or N/A.
- **Other**: Subcategories (e.g., Twitter's provided category is news, but its other section is labeled as social media).
- **Type**: App or website.




View The Slides [Here](https://docs.google.com/presentation/d/17F5YNDnMQkb7kaM0i43nTHCPjvJ795yOJSuI0WhbUE4/edit#slide=id.p)