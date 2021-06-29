# MVP List
news-connector is a news aggregator that allows users to view headlines throughout various categories. Users are able to customize their news feed and view their preferred topics via tags. Users are able to save articles. Users are able to befriend other users and share articles with their friends.

## Account System
* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Users can't use certain features without logging in (tagging categories, friends, saving / sharing articles).
* Logged in users are directed to a page showing their personalized news feed.
* Logged out users are directed to a page showing the unpersonalized / general news feed.

## Hosting on Heroku

## Articles / Newsfeed
* Articles are pulled from [News API](https://newsapi.org/) 
    * an openly available news api with "news articles published by over 80,000 worldwide sources"
* Logged out and logged in users can view a newsfeed with generic tags
    * generic tags: Headlines, USA, World, Business, Tech, Sports, Health, Science 
* Logged out and logged in users can search for articles.
    * search results are pulled live from [News API](https://newsapi.org/)
* Logged in users can customize their newsfeed by selecting their preferred tags
* Logged in users can save articles to a list and remove saved articles from the list
* Logged in users can share articles with their friends

## Tags
* Tags are news topics that allow users to customize their newsfeeds 
* Logged in users have a `Preferences Page` which includes a list of selectable tags
* Logged in users newsfeeds are customized to include articles corresponding to those selected tags
* Selected tags correlate to the `interest` table in the database 

## Saved Articles
* Articles can be saved
* Saved articles can be viewed by going to a `Saved Articles` page
* Saved articles can be deleted
    * Once a saved article is deleted it is no longer visible on the `Saved Artices` page

## Bonus Features
#### Friends
* Users can add each other as friends
* Users are shown a recommended friends list of users with shared interests / same selected tags
* Users can share articles with their friends
* Articles that have been shared with a user can be viewed on the `shared` page

#### Weather
* Logged out users will see the weather / forecast for a random (per page load) default city
    * Default cities: NY, SF, LA, London, Paris, Tokyo
* Logged in users can enter a zip code / location to get weather for a particular spot
* (bonus: display weather by user's geo-location)

## Shared Articles
