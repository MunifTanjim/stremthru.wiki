## AniList

**Used for**

- StremThru List

### Configure

- Set:
  ```
  STREMTHRU_FEATURE=+anime
  ```

## TMDB

**Used for**

- StremThru List

### Configure

- Copy _API Read Access Token_ from https://www.themoviedb.org/settings/api
- Set:
  ```
  STREMTHRU_INTEGRATION_TMDB_ACCESS_TOKEN=
  ```

## Trakt.tv

**Used for**

- StremThru List

### Configure
- Set:
  ```
  STREMTHRU_BASE_URL=https://stremthru.domain.xyz
  ```
- Register an OAuth App for Trakt.tv at https://trakt.tv/oauth/applications
  - Set _Redirect URI_ to: `${STREMTHRU_BASE_URL}/auth/trakt.tv/callback` (e.g. `https://stremthru.domain.xyz/auth/trakt.tv/callback`
  - Set _JavaScript (CORS) Origins_ to `${STREMTHRU_BASE_URL}` (e.g. `https://stremthru.domain.xyz`)
  - Copy the _Client ID_ and _Client Secret_
- Set:
  ```
  STREMTHRU_INTEGRATION_TRAKT_CLIENT_ID=
  STREMTHRU_INTEGRATION_TRAKT_CLIENT_SECRET=
  ```
