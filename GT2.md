# Connect TestLink with Jira

TestLink was connected to Jira in order to link test cases with related bug reports.

## Setup

In TestLink with admin:

- Select `Issue Tracker Management`
- Create new
- Select type `jira (interface:rest)`
- Paste in the following configuration:
```xml
<!-- Template jirarestInterface -->
<issuetracker>
<username>admin_username</username>
<password>admin_password</password>
<uribase>https://project.atlassian.net/</uribase>
<uriapi>https://project.atlassian.net/rest/api/latest/</uriapi>
<uriview>https://project.atlassian.net/browse/</uriview>
<userinteraction>0</userinteraction>
</issuetracker>
```
- You can test the connection after creation with the wrench icon. A light bulb should appear if everything is ok
- Go to `Test Project Management`
- Open existing project
- Set issue tracker to `active` and select the just created jira rest. Save.
- Go to `Execute Tests`
- Run a test
- On result page select `Link Existing Issue` under BUG Management
- Enter Jira Bug ID and save