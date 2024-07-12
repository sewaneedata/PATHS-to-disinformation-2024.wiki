**Data Description**

**Where did the data come from?**

Our data comes from YouGov and Forthright. We have three months' worth of global web browsing information provided by these organizations. Our contractor, Dr. Cardenal, has asked us to limit our scope to the USA to determine what leads people to untrustworthy sources of information.

**Know what's in the data?**
The data includes three months' worth of web tracking information, with the following details:

| Name In Data                         | Meaning                                                                                       | Notes                                                                                                           |
|:-------------------------------------|:----------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------|
| Case/Personal ID [case_id / person_id] | Unique identifiers for individuals.                                                           | The YouGov dataset has person_id while the Forthright dataset has case_id                                      |
| Start/End Time on Site [start_time / end_time] | Duration of site visits.                                                                     | The YouGov dataset only has start_time                                                                        |
| Site Duration [site_duration]        | How much time the person spent on the site in seconds.                                        | The Forthright dataset has another duration column in milliseconds                                            |
| Domain [domain]                      | Name of the website without the HTML ending, i.e., Google                                     | This is essentially the property name                                                                         |
| Extension [extension]                | Name of the website with the HTML ending, i.e., Google.com                                    |                                                                                                                |
| URL                                  | The full HTML site information                                                                |                                                                                                                |
| Iso code [Iso2]                      | Country code in these datasets is both US                                                     | This column exists because the YouGov dataset had more than just the US; however, in this project, we are only focused on the US |
| Reference Media [ref_media]          | Form of advertising or referral media that directed users to the site.                        |                                                                                                                |
| Other [other]                        | An extension of the ref_media column that serves as a secondary descriptor showing whether the site is classified as social media. |                                                                                                                |
| Political Ideology [q12_ideology / Q13] | A person's political ideology from the survey                                                | This is on a scale from 1-10. 1 being very left-leaning, 10 being very right-leaning, and 5 being neutral      |
| Political Slant [slant]              | A classification of a person's political slant                                                | 1-4 = left, 5 = neutral, 6-10 = right                                                                          |


**Why is this data important to us and our project?**

This data is crucial for understanding how people end up on untrustworthy websites. It allows us to examine the search engines used, the subsequent clicks, the time spent on these sites, and whether the sites are considered reliable or not. Additionally, we can analyze users' political views and their potential influence on the type of media consumed. This analysis is essential to identifying patterns and factors that lead to the consumption of false information.

**What kind of data is it?**

1. **Numerical Data:**
   - **Counts and Frequencies:** Number of visits to specific websites, clicks, shares, etc.
   - **Engagement Metrics:** Time spent on a page, interaction rates.
   - **Demographics:** Age, income levels, etc., if available.

2. **Strings:**
   - **Text Data:** URLs, website names, article titles, and content snippets.
   - **Categories:** Labels for types of media (reliable, unreliable, partisan, etc.), user identifiers, ideological labels.

3. **Dates:**
   - **Timestamp Data:** Date and time of website visits, interactions, and data collection points.
   - **Duration:** Length of time spent on specific websites or pages.


**Order Of Operations**


**Screener Data:**
For both the YouGov and Forthright datasets, a survey containing personal information for each individual ID was provided. We used this information to merge it with the respective datasets, allowing us to organize and extract specific details such as age group, gender, political affiliation, education level, annual household income, and race.




View The Slides [Here](https://docs.google.com/presentation/d/17F5YNDnMQkb7kaM0i43nTHCPjvJ795yOJSuI0WhbUE4/edit#slide=id.p)