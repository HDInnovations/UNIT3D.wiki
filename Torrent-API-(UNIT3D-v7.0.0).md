## Introduction

---

UNIT3D is offering a new `{JSON:API}`. This API is in its early stages but will be the start of something great. If you haven't already head over to your profile. Click Settings. Go to Security and then click the API Token tab. Set a new token.

## API Authentication

---

### Passing Tokens In Requests

There are several ways of passing the API token to Blutopia. We'll discuss each of these approaches while using the Guzzle HTTP library to demonstrate their usage. You may choose any of these approaches based on your needs to communicate with our API.

### Query String

Blutopia's API consumers may specify their token as an `api_token` query string value:

```
$response = $client->request('GET', '/api/torrents?api_token=YOURTOKENHERE);
```

### Request Payload

Blutopia's API consumers may include their API token in the request's form parameters as an `api_token`:

```
$response = $client->request('POST', '/api/torrents', [
    'headers' => [
        'Accept' => 'application/json',
    ],
    'form_params' => [
        'api_token' => YOURTOKENHERE,
    ],
]);
```

### Bearer Token
Blutopia's API consumers may provide their API token as a `Bearer` token in the `Authorization` header of the request:

```
$response = $client->request('POST', '/api/torrents', [
    'headers' => [
        'Authorization' => 'Bearer YOURTOKENHERE,
        'Accept' => 'application/json',
    ],
]);
```

## API Endpoints

---

### Upload

```
https://unit3d.site/api/torrents/upload?api_token=YOURTOKENHERE
```

| Key              | Value  | Description
|------------------|--------|-------------
| torrent          | file   | TORRENT FILE
| nfo              | file   | NFO FILE
| name             | string | TORRENT NAME
| description      | string | TORRENT DESCRIPTION
| mediainfo        | string | MEDIA INFO DUMP
| bdinfo           | string | BDINFO QUICK SUMMARY
| category_id      | int    | CATEGORY ID
| type_id          | int    | TYPE ID
| resolution_id    | int    | RESOLUTION ID
| region_id        | int    | REGION ID
| distributor_id   | int    | DISTTRIBUTOR ID
| season_number    | int    | SEASON NUMBER (TV ONLY)
| episode_number   | int    | EPISODE NUMBER (TV ONLY)
| user_id          | int    | YOUR USER ID
| tmdb             | int    | TMDB ID
| imdb             | int    | IMDB ID
| tvdb             | int    | TVDB ID
| mal              | int    | MAL ID
| igdb             | int    | IGBD ID (GAME ONLY)
| anonymous        | int    | ANONYMOUS UPLOAD?
| stream           | int    | STREAM OPTIMIZED UPLOAD?
| sd               | int    | SD UPLOAD?
| personal_release | int    | PERSONAL RELEASE UPLOAD?
| internal         | int    | INTERNAL UPLOAD? (STAFF + INTERNAL OPTION ONLY)
| featured         | int    | FEATURED? (STAFF + INTERNAL OPTION ONLY)
| free             | int    | FREELEECH? (STAFF + INTERNAL OPTION ONLY)
| doubleup         | int    | DOUBLE UPLOAD? (STAFF + INTERNAL OPTION ONLY)
| sticky           | int    | STICKY UPLOAD? (STAFF + INTERNAL OPTION ONLY)

### All Torrents (25 Per Page Default)

Example 1

```
https://unit3d.site/api/torrents?api_token=YOURTOKENHERE
```

Example 2 (100 Per Page)

```
https://unit3d.site/api/torrents?perPage=100&api_token=YOURTOKENHERE
```



### Specific Torrent By ID

Example 1

```
https://unit3d.site/api/torrents/39765?api_token=YOURTOKENHERE
```

### Filtering Torrents (Can Use All Filters Available On Site)

Available Filters:
`name`, `description`, `media info`, `bdinfo`, `uploader`, `keywords`, `startYear`, `endYear`, `categories`, `types`, `resolutions`, `genres`, `tmdbId`, `imdbId`, `tvdbId`, `malId`, `playlistId`, `collectionId`, `free`, `doubleup`, `featured`, `stream`, `sd`, `highspeed`, `internal`, `personalRelease`, `alive`, `dying`, `dead`, `fileName`, `seasonNumber`, `episodeNumber`, `perPage`

Example 1

```
https://united.site/api/torrents/filter?tmdbId=475557&categories[]=1&api_token=YOURTOKENHERE
```