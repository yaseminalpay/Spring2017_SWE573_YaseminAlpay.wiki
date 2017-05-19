## General Description
The project allows users to search funny tweets meeting a specific criteria with search filters and saving, re-executing these filters. Also users can save liked tweets and follow them on their portfolio page. 

## Functional Requirements

1. User Account Operations
   1. Not registered user shall be able to register to the system by specifying user name, e-mail and password.
   1. Not registered user shall be able to register to the system with an existing Twitter account.
   1. Registered user shall be able to sign in to the system using e-mail and password or existing Twitter account.
   2. Authenticated user shall be able to sign out of the system.
   3. Registered user shall be able to recover the password by entering e-mail information. This e-mail shall be used to request a recover link.
2. Searching Funny Tweets
   1. Any user shall be able to search funny tweets containing a keyword.
   2. Any user shall be able to advanced search funny tweets. In advanced search, user shall be able to get tweets by keyword, hashtag, user, result type (popular, recent or mixed), language and location. 
   3. Authenticated user shall be able to search funny tweets from their saved filters (specified in Req 3.)
3. Displaying most popular users and countries
   1. Any user shall be able to see searched tweets in a random order.
   1. Any user shall be able to see top 3 users for the search criteria.
   1. Any user shall be able to see top 3 countries for the search criteria.
3. Saving Search Queries
   1. Authenticated user shall be able to save search queries. This filter shall be saved to the system.
   2. Authenticated user shall be able to edit these search queries. 
   3. Authenticated user shall be able to delete saved queries.
   4. Authenticated user shall be able to execute these queries. 
4. Saving Liked Tweeets
   1. Authenticated user shall be able to like and save any tweet that is a result of a search.
   2. Authenticated user shall be able to unlike these tweets.
   3. Authenticated user shall be able to view liked tweets.


## Nonfunctional Requirements
1. Twitter API will be used.
2. Sentiment analysis tools will be used to detect the sentiment of "funny".
3. System shall be platform independent, meaning it should work in any OS. 