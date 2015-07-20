**New Features:**

1/27/15
* added registered/nonregistered users to stats page - finished off issue #59

1/28/15
* added recruiters who made companies but not job listings list to stats page
* allowed for multiple industry selection for company profile - finished off issue #36
  * changed select list to a checkbox list for industry selection
  * wrote migration to change company->industry to array
  * added multi-support for saving company profile

1/29/15
* started housing conversion by setting up controller and model placeholders and url will be under housingnew/
* formatted data for sublet
* wrote backend to add a sublet listing

2/1/15
* added Kansas City to list of suggested cities
* finished implementing adding sublets and editing sublets to the new housing site, now need to finish implementing the new sublet form
* implemented backend of viewing sublets

2/2/15
* added the new promotional video to the front page

2/4/15
* finished making the referral system's backend

2/5/15
* finished making the frontend of the recruiter system minus being able to invite contacts from Gmail

2/6/15
* still figuring out how to get Google OAuth to work with sending emails - gave up and instead just importing contacts to send a mail from info@sublite.net

2/8/15
* finished email contacts selection and send invite system!

2/10/15
* added email referral report sending
* changed email referral contacts selection to show only .edu emails

2/12/15
* finished sublet add/edit/view backend
* finished sublet editing form
* finished sublet search form and results

2/15/15
* finish sublet validations

2/17/15
* finished search, now just need to implement subletsearchresults and viewsublet

2/19/15
* wrote migration for converting existing database housing listings into new schema
* finished sublet creation and edition

2/22/15
* wrote viewsublet

2/24/15
* finished viewsublet and fixed search
* changed csv.php to sort by id

2/25/15
* added dynamic slider to sublet listing photos
* fixed referral system

2/26/15
* added student profile editing
* added sublet management
* formatted sublet searching
* finished everything else up
* merged and released!

3/1/15
* added email notification for message sending
* linkified message content
* fixed the new code for open graph support for sublets

3/2/15
* changed confirmation email message
* refactored the navbar
* added send report when searching

3/3/15
* allowed for showing new lines in messages
* saved saving of company form automatically

3/4/15
* searches now save in database rather than send email report
* refactored footer and added new team page

3/5/15
* added old faq into new faq
* added recruiter list with date and company to stats
* added fb like/share to job listing

3/6/15
* now search queries are by GET and don't need form resubmission

3/18/15
* changed landing page stats to separate jobs from sublets

3/19/15
* added map for individual listings

3/20/15
* added map for search

3/22/15
* added student forgot pass
* added housing comment feature
* added a list of sublets that have ending dates before this year to the stats page

3/26/15
* added list of unknown schools to stats

3/30/15
* add offset to map coords

3/31/15
* message reports now send to the entire group

4/9/15
* made all searching public functionality
* titled search pages

4/12/15
* added visualization graphs for student registration and messages sent
* timestamp for registration now

4/14/15
* added feedback/report a bug form
* graph for seeing search queries by city

4/19/15
* finished message browser
* added cities with counts to stats
* added Blog to navbar

4/21/15
* added facebook share reminder to sublet form and viewing an owned sublet
* new whereto page

4/26/15
* only do analytics if not admin
* finished hubs sign up page
* added mongo db connection error handling

4/27/15
* logging in redirects to page last on
* now can show more on recent listings

5/2/15
* added call-to-action dropdown for social hubs

5/18/15
* added environment flag for using different dbs for production and development (and later testing)

7/13/15
* publicized social hubs by adding a list of them

7/18/15
* geoindexed hubs and give closest hub when signing up

**Issues fixed:**

1/27/15
* solved issue of job->recruiter being changed to user viewing - remember to use $MJob->save with false as second argument to avoid replacing the job->recruiter field

1/28/15
* fixed all the job listings that were affected by the previously-fixed issue
* moved some new files to the new file structure that weren't included in the file structure change commit, will change file structure again to have all controllers/models/views/etc. within app/ instead of employers/
* fixed timezone error occurring in the header file
* put all application controllers into app/ and changed all dirpre's to use this new file structure

1/29/15
* added pass.php back to housing
* fixed privacy and terms pages

2/1/15
* added logos and banners to all company profiles that did not have them

2/3/15
* changed the notice showing page to be in same format as the rest of the pages (panel and content)
* fixed spacing on text boxes
* added text above listing url on job form telling explicitly to place the application url

3/5/15
* fixed team page font

3/8/15
* scaled down search start background
* fixed layout on messages page

3/31/15
* fixed month price search as the price is now being stored as a string
* made prices floats again

4/1/15
* fixed referring of many people

**Miscellaneous:**

1/28/15
* moved some new files to the new file structure that weren't included in the file structure change commit, will change file structure again to have all controllers/models/views/etc. within app/ instead of employers/
* set up local copy of sublite so I don't have to send test on remote server
* wrote bash script for backing up database into mongosaves/dump

2/9/15
* wrote scraper to scrape emails from orgsync

4/22/15
* messages now don't send multiple times

**Customer support:**

2/1/15
* helped add Kansas City to list of suggested cities for Sprint
* helped Andy by adding hunterschools.org to our whitelist

2/6/15
* helped Fiona reset account
* helped Dexter change company name

2/9/15
* helped Dexter fix his company name

**Lines of code:**

1/28/2015 - 14426