# Parameters
 - query: `Agent 327: Operation Barbershop` normalized (lower-case, remove non-word characters): `agent 327 operation barbershop` \
   non-word -> space, multiple space -> single, lowercase. Be aware of different scripts, such as for example [Hiragana](https://en.wikipedia.org/wiki/Hiragana)
 - type?: series, episode, movie, album, track, book…
 - date published?: [ISO 8601 partial extended calendar dates](https://en.wikipedia.org/wiki/ISO_8601#Calendar_dates) (`YYYY-MM-DD` / `YYYY-MM` / `YYYY`)
 - language?: BCP47 or ISO 639‑3 (TODO: pick one)

Ordering of results should take [edit distance](https://en.wikipedia.org/wiki/Edit_distance) and date into consideration when matching. Exact title match has highest priority

# Result list
 - ID (The MetaDB ID)
 - Type
 - Language of match
 - Title in specified language (defaulting to English)
 - List: Original title+language
 - Date published
 - List of well-known IDs: (IMDB, WikiData,Musicbrainz)