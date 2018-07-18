**Requirement 1**
Create a field on Account named "Number of Contacts". Populate this field with the number of contacts related to an account. 

**Solution 1**
Created a Inline VF Page in Account, which will get the number of contacts and show it in the screen

**Components**

VF_ContactCountController - Apex Class

VF_ContactCount - Visualforce Page

**Solution 2**
Trigger can be written in Contact and this will update the related account which will give the count of contacts.

**Components**

ContactTrigger - Apex Trigger

ContactTriggerHelper - Apex Class


***


**Requirement 2:**
Build a basic lightning component that can query a list of 10 most recently created accounts and display it using a lightning app.

**Solution**
Created a Lightning Component and App which will query the account and will display that in component

**Components**

AccountListView - Lightning Component

RecentAccounts - Lightning App


***

**Requirement 3**
Make a basic http callout and print the result using system.debug "https://postman-echo.com/get?foo1=bar1&foo2=bar2"

**Solution**

Created a Apex Class and Wrapper Class to parse the response we are getting the request.

**Components**

HttpRequestClass - Apex Class
IntegrationResponse - Apex Class