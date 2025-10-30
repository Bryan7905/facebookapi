# Facebook-like Posts API (Spring Boot + Postgres)

A tiny Spring Boot REST API for posts with:
- author (String)
- content (String)
- imageUrl (String, optional)
- createdDate (auto set)
- modifiedDate (auto updated)

All classes live in one package: `com.example.facebookapi`.

## Run

1. Create a Postgres database, e.g.:
   createdb facebookdb

2. Update `src/main/resources/application.properties` with your DB credentials.

3. Build and run:
   mvn clean package
   mvn spring-boot:run

The app will run on port 8080 by default.

## Endpoints

- POST /api/posts
  - body: { "author": "...", "content": "...", "imageUrl": "..." }
  - returns 201 with created resource

- GET /api/posts
  - list all posts

- GET /api/posts/{id}
  - get a post by id

- PUT /api/posts/{id}
  - update a post (author, content, imageUrl)

- DELETE /api/posts/{id}
  - delete a post

## Examples (curl)

Create:
curl -X POST http://localhost:8080/api/posts \
  -H "Content-Type: application/json" \
  -d '{"author":"Alice","content":"Hello world","imageUrl":"https://example.com/img.jpg"}'

List:
curl http://localhost:8080/api/posts

Get:
curl http://localhost:8080/api/posts/1

Update:
curl -X PUT http://localhost:8080/api/posts/1 \
  -H "Content-Type: application/json" \
  -d '{"author":"Alice","content":"Edited content","imageUrl":""}'

Delete:
curl -X DELETE http://localhost:8080/api/posts/1