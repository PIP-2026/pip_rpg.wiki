# `/statistics/session`
## GET
> Fetches all session entries from the database.
### Request
> URI: `/statistics/session`

params
key|value|description
---|---|---
-|-|-

body
```json
{
  "cache": {
    "context": "date (?)",
    "data": [
      "id": "int",
      "cached_at": "date (?)"
    ],
    "_comment": "context is field is not required. if absent, it is assumed to not be cached"
  },
  "_comment": "cache is optional"
}
```
### Response
body
```json
{
  "ok": "bool",
  "cacheable" : "bool",
  "custody_chain" : [
    "string"
  ],
  "rows": [
    {
      "id": "int",
      "started_at": "date (?)",
      "ended_at": "date (?)",
      "recorded_at": "date (?)"
    }
  ],
  "context": {
    "keys": {
      "id": { "of": "/statistics/session", "for": [ "/statistics/input", "/statistics/interaction/npc", "/statistics/time" ] }
    },
  },
  "_meta": "[usage/handling information for client]",
  "error": "string"
}
```

## GET
> Fetches the data of a single, specific session from the database, identified by its `id`.
### Request
> URI: `/statistics/session/:id`

params
key|value|description
---|---|---
id|int|the session_id of the session you want to retrieve

body
```json
{
  "cache": {
    "context": "date (?)",
    "data": "date (?)",
    "_comment": "context is field is not required. if absent, it is assumed to not be cached"
  },
  "_comment": "cache is optional"
}
```
### Response
body
```json
{
  "ok": "bool",
  "cacheable" : "bool",
  "custody_chain" : [
    "string"
  ],
  "row": {
    "id": "int",
    "started_at": "date (?)",
    "ended_at": "date (?)",
    "recorded_at": "date (?)"
  },
  "context": {
    "keys": {
      "id": { "of": "/statistics/session", "for": [ "/statistics/input", "/statistics/interaction/npc", "/statistics/time" ] }
    },
  },
  "_meta": "[usage/handling information for client]",
  "error": "string"
}
```

## POST
> Inserts new session data into the database.
### Request
> URI: `/statistics/session`

params
key|value|description
---|---|---
-|-|-

body
```json
{
  "started_at": "date (?)",
  "ended_at": "date (?)",
  "_throws": "400 BAD REQUEST if one or more of the fields contain invalid data",
  "cache": {
    "context": "date (?)",
    "data": "date (?)",
    "_comment": "context is field is not required. if absent, it is assumed to not be cached"
  },
  "_comment": "cache is optional"
}
```
### Response
body
```json
{
  "ok": "bool",
  "cacheable" : "bool",
  "custody_chain" : [
    "string"
  ],
  "insert_id": "int",
  "context": {
    "keys": {
      "id": { "of": "/statistics/session", "for": [ "/statistics/input", "/statistics/interaction/npc", "/statistics/time" ] }
    },
  },
  "_meta": "[usage/handling information for client]",
  "error": "string"
}
```

## PUT/PATCH
> Updates an entry of session data in the database, identified by its `id`.
### Request
> URI: `/statistics/session/:id`

params
key|value|description
---|---|---
id|int|the session_id of the session you want to modify

body
```json
{
  "started_at": "date (?)",
  "ended_at": "date (?)",
  "_comment": "one or both of 'started_at' and 'ended_at' are required. null and empty will be ignored. cache is optional",
  "_throws": "400 BAD REQUEST if neither of the fields contains valid data",
  "cache": {
    "context": "date (?)",
    "data": "date (?)",
    "_comment": "context is field is not required. if absent, it is assumed to not be cached"
  }
}
```
### Response
body
```json
{
  "ok": "bool",
  "cacheable" : "bool",
  "custody_chain" : [
    "string"
  ],
  "insert_id": "int",
  "context": {
    "keys": {
      "id": { "of": "/statistics/session", "for": [ "/statistics/input", "/statistics/interaction/npc", "/statistics/time" ] }
    },
  },
  "_meta": "[usage/handling information for client]",
  "error": "string"
}
```

## DELETE
> Deletes an entry of session data in the database, identified by its `id`.
> 
> ⚠️This process will recursively delete all entries dependent on this session `id`.
### Request
> URI: `/statistics/session/:id`

params
key|value|description
---|---|---
id|int|the session_id of the session you want to delete

body
```json
{
  "cache": {
    "context": "date (?)",
    "data": "date (?)",
    "_comment": "context is field is not required. if absent, it is assumed to not be cached"
  },
  "_comment": "cache is optional"
}
```
### Response
body
```json
{
  "ok": "bool",
  "cacheable" : "bool",
  "custody_chain" : [
    "string"
  ],
  "deletions": {
    "/statistics/session": "int",
    "/statistics/input": "int",
    "/statistics/interaction/npc": "int",
    "/statistics/time": "int",
    "_comment": "location and number of deletions"
  },
  "context": {
    "keys": {
      "id": { "of": "/statistics/session", "for": [ "/statistics/input", "/statistics/interaction/npc", "/statistics/time" ] }
    },
  },
  "_meta": "[usage/handling information for client]",
  "error": "string"
}
```