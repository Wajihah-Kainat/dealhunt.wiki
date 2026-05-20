# Rest API and Postman Testing

The Goal is to implement a REST API. We implement it so that it sends raw data (JSON/XML) to our Vue.js frontend, allowing for a dynamic user experience without page refreshes

## Backend Architecture: Created commentController, for example, to allow users to interact with deals. The CommentController acts as the entry point for all comment-related requests.

## Base URL: /api/comments.

## Format Support: Configured to handle both JSON and XML.

## Security: Uses @PreAuthorize("isAuthenticated()") to ensure only logged-in users can post.

# Testing with Postman

Set method to POST and URL to http://localhost:8080/api/comments.

In the Authorization tab, select Bearer Token and paste your JWT.

In the Body tab, send a JSON object:

JSON

`{`
  `"text": "Great deal!",`
  `"dealId": 1,`
  `"userId": 1`
`}`
Testing XML

To satisfy lab requirements for XML, change the Accept header to application/xml and send the body in XML tags. 
<img width="1299" height="832" alt="image" src="https://github.com/user-attachments/assets/176f7792-3c41-4ae5-bbb7-f5284e316bd4" />
<img width="1273" height="818" alt="image" src="https://github.com/user-attachments/assets/b7e093bf-14ee-4bc0-bbea-46709cce862c" />
