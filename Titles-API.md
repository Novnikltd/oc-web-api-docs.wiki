The Titles API will allow you to fetch all of the films currently in the OC system. These are regularly updated.

### List All Titles
GET /titles
Returns a [[Paged Result]] containing the list of Titles.

#### Filters
- "title" - String  - "John Smith" - LIKE OPERATION
- "type" - String  - "John" - LIKE "movie/episode"
- "release_date" - String  - "yyyy-mm-dd" - LIKE OPERATION
- "year" - String  - "yyyy" - WHERE OPERATION

### Get a Title By ID
GET /users/get/:id

#### Response
```javascript
{
    "status": "OK",
    "code": 200,
    "messages": "common.SUCCESSFUL_REQUEST",
    "data": {
        "rows_per_page": 1,
        "total_rows": 1031,
        "rows": [
            {
                "id": 5536,
                "input_name": "500 DAYS OF SUMMER\r",
                "title": " 500 Days of Summer",
                "type": "movie",
                "imdb_rating": null,
                "tmdb_rating": 7.2,
                "mc_user_score": "",
                "mc_critic_score": 0,
                "mc_num_of_votes": 0,
                "imdb_votes_num": null,
                "release_date": "2009-07-17",
                "year": 2009,
                "plot": "Tom (Joseph Gordon-Levitt), greeting-card writer and hopeless romantic, is caught completely off-guard when his girlfriend, Summer (Zooey Deschanel), suddenly dumps him. He reflects on their 500 days together to try to figure out where their love affair went sour, and in doing so, Tom rediscovers his true passions in life.",
                "genre": "[{\"id\":35,\"name\":\"Comedy\"},{\"id\":18,\"name\":\"Drama\"},{\"id\":10749,\"name\":\"Romance\"}]",
                "tagline": "It was almost like falling in love.",
                "poster": "/5SjtNPD1bb182vzQccvEUpXHFjN.jpg",
                "posters_collection": "[{\"aspect_ratio\":0.6481128478841,\"file_path\":\"\\/we9K5RxW6Vi8OfKtXTSqNr0cxvZ.jpg\",\"height\":2623,\"iso_639_1\":\"en\",\"vote_average\":5.4661301140174,\"vote_count\":8,\"width\":1700},{\"aspect_ratio\":0.66666666666667,\"file_path\":\"\\/a1xh0sqYFuKNu1zBmoaCVfPbqxt.jpg\",\"height\":1500,\"iso_639_1\":\"en\",\"vote_average\":5.3221288515406,\"vote_count\":5,\"width\":1000},{\"aspect_ratio\":0.66666666666667,\"file_path\":\"\\/5SjtNPD1bb182vzQccvEUpXHFjN.jpg\",\"height\":1500,\"iso_639_1\":\"en\",\"vote_average\":5.2014652014652,\"vote_count\":15,\"width\":1000},{\"aspect_ratio\":0.66666666666667,\"file_path\":\"\\/lUh47eMBKUq1OaBkNY27L3gPS6F.jpg\",\"height\":1500,\"iso_639_1\":\"en\",\"vote_average\":5.1596023024594,\"vote_count\":28,\"width\":1000},{\"aspect_ratio\":0.66666666666667,\"file_path\":\"\\/7c2Ls403MtnxXhYwsUVImL4EjOQ.jpg\",\"height\":1500,\"iso_639_1\":\"en\",\"vote_average\":5.1190476190476,\"vote_count\":17,\"width\":1000},{\"aspect_ratio\":0.66368022053756,\"file_path\":\"\\/vdvJbkZYiFh1pENAYnWV7hPtFno.jpg\",\"height\":1451,\"iso_639_1\":\"en\",\"vote_average\":5.1172707889126,\"vote_count\":4,\"wi",
                "images": "[{\"aspect_ratio\":1.7777777777778,\"file_path\":\"\\/ysaJYag4I63Ku9O812ON5faXrxo.jpg\",\"height\":720,\"iso_639_1\":\"en\",\"vote_average\":5.0319829424307,\"vote_count\":4,\"width\":1280}]",
                "background": "/yYw9cVdRJ4zzwxM2cTDXfT6JI6E.jpg",
                "country": "[{\"iso_3166_1\":\"US\",\"name\":\"United States of America\"}]",
                "language": "[{\"iso_639_1\":\"en\",\"name\":\"English\"},{\"iso_639_1\":\"fr\",\"name\":\"Fran\\u00e7ais\"},{\"iso_639_1\":\"sv\",\"name\":\"svenska\"}]",
                "production_company": "[{\"name\":\"Fox Searchlight Pictures\",\"nameID\":43},{\"name\":\"Watermark\",\"nameID\":4364},{\"name\":\"Dune Entertainment III\",\"nameID\":6332}]",
                "actors": "[{\"name\":\"Joseph Gordon-Levitt\",\"id\":24045},{\"name\":\"Zooey Deschanel\",\"id\":11664},{\"name\":\"Chlo\\u00eb Grace Moretz\",\"id\":56734},{\"name\":\"Geoffrey Arend\",\"id\":5375},{\"name\":\"Matthew Gray Gubler\",\"id\":5661},{\"name\":\"Clark Gregg\",\"id\":9048},{\"name\":\"Patricia Belcher\",\"id\":56358},{\"name\":\"Rachel Boston\",\"id\":96624},{\"name\":\"Minka Kelly\",\"id\":96625},{\"name\":\"Ian Reed Kesler\",\"id\":133591},{\"name\":\"Valente Rodriguez\",\"id\":6321},{\"name\":\"Yvette Nicole Brown\",\"id\":111513},{\"name\":\"Nicole Vicius\",\"id\":18516},{\"name\":\"Charles Walker\",\"id\":1544863},{\"name\":\"Darryl Alan Reed\",\"id\":58523},{\"name\":\"Nadine Ellis\",\"id\":168925},{\"name\":\"Alejandro Estornel\",\"id\":1282303},{\"name\":\"Gregory Thompson\",\"id\":1213913}]",
                "directors": "[{\"name\":\"Marc Webb\",\"nameID\":87742}]",
                "awards": "",
                "runtime": 95,
                "trailer": "GvU4tYxwylc",
                "budget": 7500000,
                "revenue": 60722734,
                "views": 0,
                "tmdb_popularity": null,
                "imdb_id": "tt1022603",
                "tmdb_id": 19913,
                "season_number": null,
                "fully_scraped": 0,
                "allow_update": 0,
                "featured": 0,
                "now_playing": 0,
                "created_at": "2015-12-07 11:49:56",
                "updated_at": null,
                "temp_id": null,
                "slug": "-500-Days-of-Summer"
            }
        ]
    }
}