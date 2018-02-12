The Actors API allows you to access Opencinemas Actors database.

### List All Actors
GET /actors
Returns a [[Paged Result]] containing the list of Actors.
#### Filters
"Name" - String  - "John Smith"
"Sex"  - String  - Either "M" or "F"
"birth_date" - String - In yyyy-mm-dd format

### Get an Actor By ID
GET /actors/get/:id

#### Response
```javascript
 {
    "status": "OK",
    "code": 200,
    "messages": "common.SUCCESSFUL_REQUEST",
    "data": {
        "director_id": 20,
        "director_name": "Andy Wachowski",
        "bio": "",
        "profile_path": "/nh5SBuv9cm1FByTc7dlV0zyO3GO.jpg",
        "popularity": 1.59626,
        "adult": "N",
        "create_at": "2015-12-22 04:12:20",
        "updated_at": null
    }
}