The Genres API returns a list of genres available in the Opencinema database

### List All Genres
GET /genres
Returns a [[Paged Result]] containing the list of Genres.

### Get an Actor By ID
GET /actors/get/:genre_name(string)

#### Response
```javascript
{
    "status": "OK",
    "code": 200,
    "messages": "common.SUCCESSFUL_REQUEST",
    "data": {
        "genre_name": "Action"
    }
}