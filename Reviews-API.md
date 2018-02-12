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
        "id": 3187,
        "name": "\tCharles Bonet",
        "bio": null,
        "sex": null,
        "full_bio_link": "http://www.imdb.com/name/nm0094312",
        "birth_date": null,
        "birth_place": null,
        "awards": null,
        "image": null,
        "imdb_id": "nm0094312",
        "views": 0,
        "tmdb_id": 150654,
        "fully_scraped": 0,
        "allow_update": 1,
        "created_at": "2016-01-05 15:26:31",
        "updated_at": "2016-01-05 15:26:31",
        "temp_id": null
    }
}