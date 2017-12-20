Here a list of existing endpoints used by the Vuedium SPA.

## Create a new post
Endpoint `POST /post`

Request body

`{`
   `title: {title},`
   `description: {title},`
   `is_published: {true|false|0|1}`
`}`

This request is atended by the `Leftaro\App\Controller\PostController` , and since you are calling a collection using the HTTP POST method, the related handler will be `PostController::postCollectionAction`. The code looks like:

