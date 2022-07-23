## Todo list of implemented API endpoints
Based on the format from the [Twitter API documentation](https://developer.twitter.com/en/docs).

If an endpoint has not yet been implemented, it can still be requested by [making a custom request to the Twitter API](https://github.com/robertodoering/twitter_api/wiki/Making-a-custom-request-to-the-Twitter-API).

- Accounts and users
  - [ ] Manage account settings and profile
  - [ ] Mute, block, and report users
  - [x] Follow, search, and get users
  - [x] Create and manage lists

- Tweets
  - [x] Post, retrieve, and engage with Tweets
  - [x] Get Tweet timelines
  - [ ] Curate a collection of Tweets
  - [ ] Search Tweets
    - [x] Standard search API
    - [ ] Premium search APIs
    - [ ] Enterprise search APIs

- Direct Messages
  - not yet implemented

- Media
  - [ ] Upload media
    - [x] media/upload (INIT)
    - [x] media/upload (APPEND)
    - [x] media/upload (STATUS)
    - [x] media/upload (FINALIZE)
    - [ ] media/metadata/create
    - [ ] media/subtitles/delete
    - [ ] media/subtitles/create

- Trends
  - [x] Get trends near a location
  - [x] Get locations with trending topics

- Geo
  - not yet implemented