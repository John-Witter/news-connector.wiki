## `/api/users`
* `GET /` returns all info for all users
* `GET /:id` returns info for given user

## `/api/auth`
* `GET /` returns info for logged in user
* `POST /signup` adds a new user to the db
* `POST /login` logs in a user
* `DELETE /` logs out the user

## `/api/tags`
* `GET /` returns info for all tags in the db

## `/api/userTags`
* `GET /:id` returns all tags that a given user has selected
* `POST /:userId` adds a tag to the current user's selected tags
* `DELETE /:id` delete the specified tag from the given user's selected tags

## `/api/interests`
* `GET /` returns all of the user's user-created interests
* `POST /` add an interest / topic of headlines to view in the newsfeed
* `PUT /:id` update the title of the interest with the given id
* `DELETE /:id` delete the interest with the given id from the user's interests

## `/api/saved`
* `GET /articles/:id` returns single saved article for the given article id
* `GET /:userId` returns all saved articles for the given user
* `POST /:id` adds an article to the user's saved articles list
* `DELETE /articles/:id` removes an article from the user's saved articles list