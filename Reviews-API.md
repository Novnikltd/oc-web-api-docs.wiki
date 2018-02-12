The Reviews API allows you access the reviews left for venues and movies.


## Important Notes
Its important to understand that the `type ` references either a venue or movie.

- `type = 1` suggests that the review is for a venue, in result the `item_id` references a venue
- `type = 2` suggests that the review is for a movie, in result the `item_id` references a movie/title

### List All Reviews
GET /reviews
Returns a [[Paged Result]] containing the list of Reviews.
#### Filters
- "author" - String  - "John Smith"
- "item_id"  - Numeric - References either a movie or venue
- "user_id" - Numeric 
- "type" - Numeric - (1 = venue), (2 = movie)

### Get an Reviews By ID
GET /reviews/get/:id

### Update a new Review
PATCH /reviews/update

Please note that the body is a required field. This field must be passed with every request.

##### Fields
- "Body" - TEXT -The body of the review
- "score" - Numeric - The review score between 0 and 5 in decimal format
- "type" - Numeric - The type of review, either for a venue(1) or movie(2).
- "user_id" - Numeric - User id who left this review
 
### Create a new Review
POST /reviews/create
##### Required Fields
- "Body" - TEXT -The body of the review
- "score" - Numeric - The review score between 0 and 5 in decimal format
- "type" - Numeric - The type of review, either for a venue(1) or movie(2).
- "user_id" - Numeric - User id who left this review
 
#### Response
```javascript
{
    "status": "OK",
    "code": 200,
    "messages": "common.SUCCESSFUL_REQUEST",
    "data": {
        "id": 4,
        "author": "Goran N.",
        "body": "This is a random Review left for a venue. Type is equal to 1.",
        "score": 4,
        "type": 1,
        "link": null,
        "item_id": 24,
        "user_id": 1,
        "created_at": "2015-09-25 12:16:41",
        "updated_at": "2018-02-12 00:38:33"
    }
}