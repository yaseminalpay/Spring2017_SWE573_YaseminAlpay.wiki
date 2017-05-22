# Test Cases

1. Registering
   1. Open browser and enter application
   2. Enter sign-up page
   3. Enter username – password and e-mail information

Assertion: 
* Non-registered user is registered and can be signed in.

***




2. Signing In via Twitter Account
   1. 	Open browser and enter application
   1. 	Enter sign-in page
   1. 	Select authentication via Twitter Account
   1. 	Type username of already authenticated Twitter Account
   1. 	Type password of already authenticated Twitter Account
   1. 	Complete sign-in

Assertion: 
* Verify application introduces a Twitter account signing in window.
* Verify application is able to authenticate the user via existing Twitter account.


***

3. Signing In via e-Mail
   1. Open browser and enter application
   1. Enter sign-in page
   1. Select authentication via funny tweets account.
   1. Type username of already authenticated account.
   1. Type password of already authenticated account.
   1. Complete sign-in

Assertion: 
* Verify application introduces a normal account signing in window.
* Verify application is able to authenticate the user via existing funny tweet account.


***




4. Signing Out
   1. Open browser and enter application
   1. Enter sign-in page
   1. Select authentication via funny tweets account.
   1. Type username of already authenticated account.
   1. Type password of already authenticated account.
   1. Complete sign-in
   1. After some time click sign-out button.

Assertion: 
* Verify that the user cannot be authenticated unless a new sign-in.

***


5. Password Recovery
   1. Open browser and enter application
   1. Enter sign-in page
   1. Press recovery password button
   1. Enter your valid e-mail address 

Assertion: 
* Verify that the system sends a password resetting e-mail.
* Verify that the system resets the password.

***



6. Keyword Searching
   1. Open browser and enter application
   1. Sign in the application
   1. Open search tweets page
   1. Enter keyword to the search field

Assertion: 
* Verify that keyword entered related tweets can be retrieved from Twitter.
* Verify that the system will list the acquired tweets one-by-one on the browser.
***




7. Advanced Searching
   1. Open browser and enter application
   1. Sign in the application
   1. Open search tweets page
   1. Select advance search window
   1. Search by hashtag
   1. Search by username
   1. Search by result type (popular, recent or mixed)
   1. Search by language
   1. Search by location
   1. Search by any composition of different attributes

Assertion: 
* Verify that advance search acquire the correct results according to the given attributes.
* Verify that advance search results are listed on the browser one-by-one.

***


8. Popular Listings
   1. Open browser and enter application
   1. Sign in the application
   1. Open search tweets page
   1. Do a keyword search
   1. Select the popular countries option
   1. Select the popular owners option

Assertion: 
* Verify that the acquired tweets are listed according to the popularity of countries.
* Verify that the acquired tweets are listed according to the popularity of owners.

***


9. Query Saving
   1. Open browser and enter application
   1. Sign in the application
   1. Open search tweets page
   1. Do an advanced search on browser
   1. Save the query created
   1. Give a name to the search query

Assertion: 
* Verify that the query created can be re-reached again.
* Verify that the query saved can be used again and the fields are filled automatically.


***

10.Query Editing
   1. Open browser and enter application
   1. Sign in the application
   1. Open search tweets page
   1. Open saved queries
   1. Edit query fields
   1. Save the query again

Assertion: 
* Verify that the query created can be loaded with the correct attributes while saved.
* Verify that the new attributes (modified) can be saved again.

***

11.Query Deleting
   1. Open browser and enter application
   1. Sign in the application
   1. Open search tweets page
   1. Open saved queries
   1. Delete the selected queries

Assertion: 
Verify that the query saved before can be deleted with no fail from the data storage.

***

12.Like Tweets
   1. Open browser and enter application
   1. Sign in the application
   1. Open search tweets page
   1. Do an advance tweet search
   1. Select tweets to like
   1. Save the liked tweets

Assertion: 
* Verify that the query saved before can be deleted with no fail from the data storage

***

13.Unlike Tweets
   1. Open browser and enter application
   1. Sign in the application
   1. Open search tweets page
   1. List the liked tweets for the user
   1. Select tweets to unlike
   1. Save the tweets

Assertion: 
* Verify that the liked tweets are deleted after being selected as unliked.
