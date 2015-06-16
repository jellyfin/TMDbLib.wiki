### About - Methods from TMDb
Below are all the endpoints in TMDb, taken from [apiary](http://docs.themoviedb.apiary.io/).

They're split into groups, depending on if they're data endpoints, or other.

### Other

##### Configuration
- /configuration

##### Authentication
- /authentication/token/new
- /authentication/token/validate_with_login
- /authentication/session/new
- /authentication/guest_session/new

##### Certifications
- /certification/movie/list
- /certification/tv/list

##### Changes
- /movie/changes
- /person/changes
- /tv/changes

##### Credits
- /credit/{credit_id}

##### Discover
- /discover/movie
- /discover/tv

##### Find
- /find/{id}

##### Genres
- /genre/movie/list
- /genre/tv/list
- /genre/{id}/movies

##### Guest Sessions
- /guest_session/{guest_session_id}/rated_movies

##### Jobs
- /job/list

##### Lists
- /list/{id}
- /list/{id}/item_status
- /list
- /list/{id}/add_item
- /list/{id}/remove_item
- /list/{id}/clear

##### Reviews
- /review/{id}

##### Search
- /search/company
- /search/collection
- /search/keyword
- /search/list
- /search/movie
- /search/multi
- /search/person
- /search/tv

##### Timezones
- /timezones/list

### Data

##### Account
- /account
- /account/{id}/lists
- /account/{id}/favorite/movies
- /account/{id}/favorite/tv
- /account/{id}/favorite
- /account/{id}/rated/movies
- /account/{id}/rated/tv
- /account/{id}/rated/tv/episodes
- /account/{id}/watchlist/movies
- /account/{id}/watchlist/tv
- /account/{id}/watchlist

##### Collections
- /collection/{id}
- /collection/{id}/images

##### Companies
- /company/{id}
- /company/{id}/movies

##### Keywords
- /keyword/{id}
- /keyword/{id}/movies

##### Movies
- /movie/{id}
- /movie/{id}/account_states
- /movie/{id}/alternative_titles
- /movie/{id}/credits
- /movie/{id}/images
- /movie/{id}/keywords
- /movie/{id}/releases
- /movie/{id}/videos
- /movie/{id}/translations
- /movie/{id}/similar
- /movie/{id}/reviews
- /movie/{id}/lists
- /movie/{id}/changes
- /movie/{id}/rating
- /movie/latest
- /movie/upcoming
- /movie/now_playing
- /movie/popular
- /movie/top_rated

##### Networks
- /network/{id}

##### People
- /person/{id}
- /person/{id}/movie_credits
- /person/{id}/tv_credits
- /person/{id}/combined_credits
- /person/{id}/external_ids
- /person/{id}/images
- /person/{id}/tagged_images
- /person/{id}/changes
- /person/popular
- /person/latest

##### TV
- /tv/{id}
- /tv/{id}/account_states
- /tv/{id}/alternative_titles
- /tv/{id}/changes
- /tv/{id}/content_ratings
- /tv/{id}/credits
- /tv/{id}/external_ids
- /tv/{id}/images
- /tv/{id}/keywords
- /tv/{id}/rating
- /tv/{id}/similar
- /tv/{id}/translations
- /tv/{id}/videos
- /tv/latest
- /tv/on_the_air
- /tv/airing_today
- /tv/top_rated
- /tv/popular

##### TV Seasons
- /tv/{id}/season/{season_number}
- /tv/season/{id}/changes
- /tv/{id}/season/{season_number}/account_states
- /tv/{id}/season/{season_number}/credits
- /tv/{id}/season/{season_number}/external_ids
- /tv/{id}/season/{season_number}/images
- /tv/{id}/season/{season_number}/videos

##### TV Episodes
- /tv/{id}/season/{season_number}/episode/{episode_number}
- /tv/episode/{id}/changes
- /tv/{id}/season/{season_number}/episode/{episode_number}/account_states
- /tv/{id}/season/{season_number}/episode/{episode_number}/credits
- /tv/{id}/season/{season_number}/episode/{episode_number}/external_ids
- /tv/{id}/season/{season_number}/episode/{episode_number}/images
- /tv/{id}/season/{season_number}/episode/{episode_number}/rating
- /tv/{id}/season/{season_number}/episode/{episode_number}/videos