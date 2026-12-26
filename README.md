# fman API Contract

This repository contains values shared by `fman-api` and the `fman` desktop application.
`enums.json` is the machine-readable enum contract, and this README also documents the settings
sync and Describe changes payloads. The contract has no version field because each consumer pins
it through its `contract/` Git submodule commit.

## Enum shape

Each enum is an object with sorted, unique `values`, a `direction`, and a `description` naming
the API field where the enum appears:

```json
{
  "PluginSource": {
    "values": ["catalog", "github"],
    "direction": "api_to_client",
    "description": "PluginListEntry.source"
  }
}
```

## Change order

- For `api_to_client`, update this contract and release clients that know the new value before
  the API emits it.
- For `client_to_api`, update this contract and the API before the client sends the new value.
- To remove a value, stop emitting or accepting it at the API first, remove it from this contract,
  then remove it from clients.
- Never rename a value. Treat a rename as adding a new value and removing the old one.
- Add a shared enum here in the same change that introduces it.
- An enum's `description` names every field that uses it. Using an existing enum for another
  field therefore changes this contract too, even when its values stay the same.

`fman-api` produces and exports these values from its enums. `fman` consumes them and must skip
unknown values rather than failing the full response.

## Operating system names

`SyncedSettingsOs` is used by three fields:

| Field | Request |
| --- | --- |
| Path segment `{os}` | `GET` and `PUT /api/v1/settings/{os}/{kind}` |
| `AppErrorReport.platform` | `POST /api/v1/app-errors` |
| `MetricEventBatch.platform` | `POST /api/v1/metrics/events` |

Clients send exactly `Linux`, `Mac` or `Windows`.

`POST /api/v1/app-errors` also accepts `linux`, `mac` and `windows`, only because already released
fman++ versions send them, and stores the canonical name. These aliases are not enum values. New
clients must not rely on them, and the other two fields do not accept them.

## Settings sync

Both operations require the fman account bearer token. The API scopes every document to the user
identified by that token and stores one document per `(user, os, kind)`.

### Kinds

`os` is `Linux`, `Mac` or `Windows`. `kind` is one of these `SyncedSettingsKind` values:

| `kind` | fman user file | Required top-level JSON type of `content` |
| --- | --- | --- |
| `key_bindings` | `Key Bindings (<OS>).json` | array |
| `viewer_key_bindings` | `Viewer Key Bindings (<OS>).json` | array |
| `command_titles` | `Command Titles (<OS>).json` | object |
| `command_keywords` | `Command Keywords (<OS>).json` | object |
| `favorites_layouts` | `Favorites Layouts (<OS>).json` | object |

### Document shape

Both operations return a document with this shape:

```json
{
  "os": "Windows",
  "kind": "key_bindings",
  "revision": 3,
  "content": [{"keys": ["Ctrl+Q"], "command": "quit"}],
  "updated_at": "2026-11-08T17:00:00+00:00"
}
```

`revision` is an integer that starts at 1 and increases with each accepted save. `content` is
the whole settings file as fman writes it, represented as parsed JSON rather than an escaped
string. The API checks only the required top-level type and that the encoded `content` is no
larger than 262144 bytes (256 KiB); it does not validate individual entries.

### Load

`GET /api/v1/settings/{os}/{kind}` returns `200` with the document. When no document has been
stored, it returns `404` with `{"error": true, "message": "..."}`.

### Save

`PUT /api/v1/settings/{os}/{kind}` accepts this body:

```json
{
  "base_revision": 3,
  "content": [{"keys": ["Ctrl+Q"], "command": "quit"}]
}
```

`base_revision` is the revision the client last loaded or saved, or `null` when it has none. The
first save therefore uses `null`. A save is accepted when `base_revision` matches the stored
revision, or when it is `null` and no document is stored. The API returns `200` with the new
document.

If another installation saved since the client's last load, the API returns `409` with
`{"error": true, "message": "...", "current": <stored document>}` and writes nothing. The
client shows the user the choice and, to keep its own copy, saves again with `current.revision`
as `base_revision`.

There is no delete operation.

### Errors

- An unknown `os` or `kind` returns `404` because the route does not match.
- Wrong `content` type, content larger than 262144 encoded bytes, a missing field, or a
  non-integer non-null `base_revision` returns `422` in the existing
  `{"error": true, "message": "...", "details": {"<field>": "<message>"}}` form, where
  `details` maps each invalid field to its error message.
- A missing or invalid bearer token returns `401`.

### Change order

`SyncedSettingsKind` and `SyncedSettingsOs` are `client_to_api` values: add a new kind or OS here
and in `fman-api` before `fman` sends it.

## Describe changes

All three proposed routes require the fman account bearer token. `fman-api` passes each request
to the AI service using the signed-in user's own AI account, with the AI service handling all
request and result storage.

### Start a request

`POST /api/v1/describe-changes` accepts this body:

```json
{
  "message": "prefix all files with the current date",
  "current_time": "2026-12-26 14:03:11",
  "folder_name": "trip",
  "other_folder_name": "backup",
  "items": [
    {"name": "a.jpg", "is_directory": false, "size_bytes": 1234, "modified_at": "2026-01-15 14:30:22"}
  ]
}
```

- `message` contains what the user typed and must be 3 to 5000 bytes of UTF-8.
- `current_time` is the client's local time in `YYYY-MM-DD HH:MM:SS` format. The AI uses it to
  interpret "today".
- `folder_name` is the folder's name alone, up to 255 characters.
- `other_folder_name` is the other pane's folder name, or `null` when that pane is not a local
  folder.
- `items` contains 1 to 100 entries. The upper bound is configurable on the server. Each entry
  has these fields:
  - `name` is a file or folder name of up to 255 characters without `/` or `\`.
  - `is_directory` is a boolean.
  - `size_bytes` is a non-negative integer or `null`.
  - `modified_at` is in `YYYY-MM-DD HH:MM:SS` format or is `null`.

The API returns `202` with `{"id": 789}`.

### Refine a request

`POST /api/v1/describe-changes/{id}/messages` accepts `{"message": "use underscores instead"}`.
The same message length rule applies. The API returns `202` with `{"id": 789}`. The AI sees the
earlier answer for this request. The original file list is sent only when the request starts.

### Read the result

`GET /api/v1/describe-changes/{id}` returns `202` with `{"id": 789}` while the AI is working.
The client asks again after a short wait. When the answer is ready, the API returns `200` with
a body like this:

```json
{
  "id": 789,
  "message": null,
  "operations": [
    {"type": "rename", "from": "a.jpg", "to": "2026-12-26_a.jpg", "other_pane": false}
  ]
}
```

- `operations[].type` is a `ChangeOperationType` value (`copy`, `delete`, `move` or `rename`).
- `from` is the name of one item sent in the request.
- `to` is a file name for `rename`, a relative path with `/` between its parts for `move` and
  `copy`, and `null` for `delete`.
- `other_pane` is `true` when a `move` or `copy` targets the other pane's folder. In every other
  case it is `false`.
- `message` is `null` when the AI produces operations. If the AI could not produce operations,
  `message` contains the AI's own text and `operations` is empty.

The API checks only the shape of the AI's answer. The client checks every operation against its
folders before showing or applying it and skips any operation with an unknown `type`.

### Errors

Errors use the existing `{"error": true, "message": "...", "details": {...}}` form. Only `422`
includes `details`.

- `401` when the bearer token is missing or invalid, or the AI service rejects the user's stored
  AI account token. The user signs in again.
- `404` when the request ID is unknown or belongs to another user.
- `422` when validation fails.
- `429` when too many requests come from the same address or the user reaches their daily AI limit.
- `502` when the AI service fails.

### Change order

`ChangeOperationType` is an `api_to_client` enum. Add new operation types here and release an
`fman` version that recognizes them before `fman-api` returns them.
