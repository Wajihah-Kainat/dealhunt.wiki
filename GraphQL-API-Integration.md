# GraphQL API Integration

We choose to do it with the comment component

## Approach: Schema-First (Defined the data model in .graphqls first). Co-existence: Both REST and GraphQL APIs are active.

## Steps:

Added the dependency first in pom.xml
Created a schema in resourse folder

`````type Query {`````
    `````allComments: [Comment]`````
`````}`````

`````type Mutation {`````
    `````addComment(text: String!, dealId: ID!, userId: ID!): Comment`````
``````}``````

`````type Comment {`````
    `````commentId: ID`````
    `````text: String`````
    `````userId: ID`````
    `````dealId: ID`````
`````}`````
Added a new controller, CommentGraphQLController.java using @QueryMapping and @MutationMapping to resolve requests by calling the existing CommentService 
<img width="1903" height="923" alt="image" src="https://github.com/user-attachments/assets/d9598b6b-2870-4949-bbd7-9ee56cc26595" />
<img width="1894" height="909" alt="image" src="https://github.com/user-attachments/assets/c27dbf28-0368-4b4c-8add-a0ee0298a01b" />

The above ss shows that graphql only gives the data we asked for i.e Comment Id and Comment text whereas, Rest API shows all the data no matter what you ask for to fetch