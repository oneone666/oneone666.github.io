---
outline: deep
---

# Southbound API

Our Southbound API allows you to automate the purchase of in-game items.

::: tip
All Southbound API endpoints require authentication. Refer to the [Authentication](/guide/authentication.md) guide for details.
:::

::: tip
To sign your API requests with a secret key, follow the instructions in the [Signing Requests](/guide/signing-requests.md) guide.
:::

## Player Fields and Role List

Each game needs different player information. This section shows which fields to send in [List Game Characters](#list-game-characters) and [Create Order](#create-order).

::: tip Postman collection
Download the <a href="/postman/southbound-v1.postman_collection.json" download>Southbound V1 Postman collection</a>. It signs requests for you and has a working flow with commented sample responses for each type below.
:::

### Find the Game Type

Call [Show Game Info](#show-game-info) and read `fields`, then use this table:

| Type | `fields` | Send in Create Order | Role list? |
| ---- | -------- | -------------------- | ---------- |
| [A. User ID only](#type-a-user-id-only) | `["user_id"]` | `user_id` | No |
| [B. User ID and Zone ID](#type-b-user-id-and-zone-id) | `["user_id", "server"]` | `user_id`, `server` | No |
| [C. User ID and server](#type-c-user-id-and-server) | `["user_id", "server_id"]` | `user_id`, `server_id` | No |
| [D. Role list](#type-d-role-list) | `["user_id"]`, and the game is listed below | `user_id`, `server_id`, `character_id`, `character_name` | **Yes** |
| [E. Server list, then role list](#type-e-server-list-then-role-list) | `[]` (empty) | `user_id`, `server_id`, `character_id`, `character_name` | **Yes** |

- Send every name in `fields` exactly as written. `server` and `server_id` are different fields.
- For types A, B and C, leave out `character_id` and `character_name`.
- A few games have an extra field, such as `charname`. Send it in the same way.

### Games That Need a Role List

Only these games need `character_id` and `character_name`:

| Game | Slug | Type | Server comes from |
| ---- | ---- | ---- | ----------------- |
| 完美世界W (Perfect World W) | `perfect-world-w` | D | Chosen character |
| 天龍八部2：新世界 | `tlbb2` | D | Chosen character |
| Hero Go 勇士不要停 | `hero-go` | D | Chosen character |
| Dungeon of Exile | `dungeon-of-exile` | D | Chosen character |
| Grand Crown: Pandora's Fate | `grand-crown` | D | Chosen character |
| Twilight Chronicle: Idle RPG | `twilight-chronicle-idle-rpg` | D | Chosen character |
| Scarlet Girls | `scarlet-girls` | D | Chosen character |
| X-Samkok | `x-samkok` | D (`fields` is empty) | Chosen character; List Game Servers is not available |
| MU Ascension | `mu-ascension` | E | List Game Servers |
| MU Monarch SEA | `mu-monarch-sea` | E | List Game Servers |
| Ragnarok Origin Global | `ragnarok-origin-global` | E | List Game Servers |
| 屍戰王朝 (Zombie Dynasty) | `zombie-dynasty` | E | List Game Servers |

### Why Is the Server List Empty?

An empty list from [List Game Servers](#list-game-servers) is a normal result. What to do depends on `fields`:

| `fields` contains | Meaning |
| ----------------- | ------- |
| Neither `server` nor `server_id` | The game has no server to choose. For type D games, the server comes from the chosen character. |
| `server` | The player types the Zone ID. |
| `server_id` | The player types the server ID shown in the game, for example in Magic Chess: Go Go. If the game normally has a list to choose from, try again later. |

### Type A: User ID Only

Examples: Free Fire SGMY, League of Legends Malaysia, Dragon Raja, Call of Duty Mobile Garena SGMY.

```json
{
  "game_id": "01a08fc8-7a79-7212-a812-8fdb1d94c7b3",
  "item_id": 2376,
  "user_id": "1234567890"
}
```

For League of Legends, `user_id` is the full Riot ID including the tag, for example `Sample#MY1`. In a URL, write `#` as `%23`.

### Type B: User ID and Zone ID

Examples: Mobile Legends SG/MY, Indonesia, Philippines and Thailand.

The Zone ID goes in `server`, not `server_id`. For a player shown as `123456789 (1234)`:

```json
{
  "game_id": "01a18acd-231b-7203-9218-bf41280322db",
  "item_id": 6284,
  "user_id": "123456789",
  "server": "1234"
}
```

### Type C: User ID and Server

Examples: Love and Deepspace, Wuthering Waves.

Use the `id` returned by [List Game Servers](#list-game-servers) as `server_id`:

```json
{
  "game_id": "01a08fc8-98ef-731a-af63-d775f62ace54",
  "item_id": 3517,
  "user_id": "123456789",
  "server_id": "Asia"
}
```

### Type D: Role List

Example: Perfect World W.

1. Ask the player for their account User ID.
2. Call [List Game Characters](#list-game-characters) with `user_id`.
3. Show the returned characters and let the player choose one.
4. Copy the chosen character into Create Order:

| Character response | Create Order field |
| ------------------ | ------------------ |
| `id`               | `character_id` |
| `name`             | `character_name` |
| `server_id`        | `server_id` |
| `server_name`      | `server_name` (optional) |
| `level`            | `character_level` (optional) |
| `user_id`, when returned | `user_id`, instead of the value the player typed |

```json
{
  "game_id": "9cdef7c4-f75e-4cb2-b863-58ea9387d637",
  "item_id": 41,
  "user_id": "733000000000001",
  "server_id": "10001",
  "server_name": "神魔之戰",
  "character_id": "2820000000000000001",
  "character_name": "SampleHero"
}
```

::: warning
`user_id` is the player's **account** User ID. Do not send the character ID or a login name as `user_id`, or the top-up can fail.
:::

### Type E: Server List, Then Role List

Example: MU Ascension.

1. Call [List Game Servers](#list-game-servers) and let the player choose a server.
2. Call [List Game Characters](#list-game-characters) with `account_id` and `server_id`.
3. Copy the chosen character into Create Order, using the table in [Type D](#type-d-role-list). If the character has no `server_id`, send the one the player chose.

What to send as `account_id`:

| Game | `account_id` |
| ---- | ------------ |
| MU Ascension, MU Monarch SEA | Character name |
| Ragnarok Origin Global | Game account ID |
| 屍戰王朝 (Zombie Dynasty) | Character ID. Send the same value as `user_id` in Create Order. |

```json
{
  "game_id": "9ecc5616-b66a-4bc0-a577-df76e1394c86",
  "item_id": 247,
  "user_id": "172000000000000001",
  "server_id": "365",
  "server_name": "Asgard-1",
  "character_id": "1690000000000000001",
  "character_name": "SampleKnight"
}
```

## Endpoints

### Login

POST `/api/southbound/login`

Authenticate using email and password. Returns a token for subsequent requests.

::: warning
Each login invalidates your previous token and creates a new secret key. Log in once and reuse both values.
:::

::: details Body Parameters

| Parameter | Type   | Required | Description |
| --------- | ------ | -------- | ----------- |
| email     | string | yes      | email       |
| password  | string | yes      | Password    |

:::

```json
{
  "email": "user@example.net",
  "password": "password"
}
```

::: details Response Fields

| Field      | Type   | Description          |
| ---------- | ------ | -------------------- |
| token      | string | Authentication token |
| secret_key | string | Secret key           |

:::

::: code-group

```json [200]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": {
    "token": "193|zlVt7FvH4ztrzSl41lzTCatF1hUDnzSkPhmKcGBla5842e91",
    "secret_key": "Ld3ADYhSkpt3p7S5n7MejEP2nyz4rRjT"
  }
}
```

```json [401]
{
  "status": "error",
  "code": 401,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Invalid credentials"
  },
  "data": null
}
```

```json [422]
{
  "status": "error",
  "code": 422,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The email field is required. (and 1 more error)",
    "errors": {
      "email": "The email field is required.",
      "password": "The password field is required."
    }
  },
  "data": null
}
```

:::

<hr />

### List Games <Badge text="Requires authentication" type="warning"/>

GET `/api/southbound/games`

Retrieve the games enabled for your account. A game that is not in this list cannot be ordered, even if it is on the website.

::: details Headers

| Header        | Type   | Required | Description  |
| ------------- | ------ | -------- | ------------ |
| Authorization | string | yes      | Bearer token |
| X-Signature   | string | yes      | Signature    |

:::

::: details Query Parameters

| Parameter | Type    | Required | Description                               |
| --------- | ------- | -------- | ----------------------------------------- |
| page      | integer | no       | Page number. Default `1`                  |
| per_page  | integer | no       | Games per page. Default `20`, maximum `100` |

:::

::: details Response Fields

| Field | Type  | Description                           |
| ----- | ----- | ------------------------------------- |
| data  | array | List of [`Game Object`](#game-object) |
| links | array | Pagination links                      |
| meta  | array | Pagination metadata                   |

:::

::: code-group

```json [200]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": [
    {
      "type": "game",
      "id": "4319f52b-1b97-439f-b2f3-b24ad70099ae",
      "slug": "ragnarok-origin-global",
      "name": "Ragnarok Origin Global",
      "image": "https://games.oneone.com/storage/games/ragnarok.png",
      "thumbnail": "https://games.oneone.com/storage/games/ragnarok-thumbnail.png"
    }
  ],
  "links": {
    "first": "https://games.oneone.com/api/southbound/games?page=1",
    "last": "https://games.oneone.com/api/southbound/games?page=9",
    "prev": null,
    "next": "https://games.oneone.com/api/southbound/games?page=2"
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 9,
    "path": "https://games.oneone.com/api/southbound/games",
    "per_page": 20,
    "to": 20,
    "total": 178
  }
}
```

```json [500]
{
  "status": "error",
  "code": 500,
  "error": {
    "code": "LIST_ERROR",
    "message": "Failed to retrieve list of resources",
    "tracking": "e61d7830-ec2f-4c7e-91fc-4cc3bef19865"
  },
  "data": null
}
```

:::

<hr />

### Show Game Info <Badge text="Requires authentication" type="warning"/>

GET `/api/southbound/games/{uuid}`

Retrieve a game and the player fields it needs. See [Player Fields and Role List](#player-fields-and-role-list) for how to use `fields`.

::: details Headers

| Header        | Type   | Required | Description  |
| ------------- | ------ | -------- | ------------ |
| Authorization | string | yes      | Bearer token |
| X-Signature   | string | yes      | Signature    |

:::

::: details URL Parameters

| Parameter | Type   | Required | Description |
| --------- | ------ | -------- | ----------- |
| uuid      | string | yes      | Game ID     |

:::

::: details Response Fields

| Field | Type   | Description                   |
| ----- | ------ | ----------------------------- |
| data  | object | [`Game Object`](#game-object) |

:::

::: code-group

```json [200]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": {
    "type": "game",
    "id": "01a18acd-231b-7203-9218-bf41280322db",
    "slug": "mlbb-sgmy",
    "name": "Mobile Legends SG/MY",
    "image": "https://games.oneone.com/storage/games/mobile-legends.png",
    "thumbnail": "https://games.oneone.com/storage/games/mobile-legends-thumbnail.png",
    "fields": ["user_id", "server"]
  }
}
```

```json [404]
{
  "status": "error",
  "code": 404,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Resource not found"
  },
  "data": null
}
```

```json [500]
{
  "status": "error",
  "code": 500,
  "error": {
    "code": "SHOW_ERROR",
    "message": "Failed to retrieve resource",
    "tracking": "01cf630e-7f9c-49a3-badd-238ea7da7a72"
  },
  "data": null
}
```

:::

<hr />

### List Game Servers <Badge text="Requires authentication" type="warning"/>

GET `/api/southbound/games/{uuid}/servers`

Retrieve the servers a player can choose from. An empty list is a normal result for many games. See [Why Is the Server List Empty?](#why-is-the-server-list-empty)

::: details Headers

| Header        | Type   | Required | Description  |
| ------------- | ------ | -------- | ------------ |
| Authorization | string | yes      | Bearer token |
| X-Signature   | string | yes      | Signature    |

:::

::: details URL Parameters

| Parameter | Type   | Required | Description |
| --------- | ------ | -------- | ----------- |
| uuid      | string | yes      | Game ID     |

:::

::: details Response Fields

| Field | Type  | Description                           |
| ----- | ----- | ------------------------------------- |
| data  | array | List of [`Game Server`](#game-server) |

:::

::: code-group

```json [200 - Server list]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": [
    {
      "type": "game_server",
      "id": "246",
      "name": "Prontera"
    }
  ]
}
```

```json [200 - No server to choose]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": []
}
```

```json [404]
{
  "status": "error",
  "code": 404,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Resource not found"
  },
  "data": null
}
```

```json [500]
{
  "status": "error",
  "code": 500,
  "error": {
    "code": "LIST_ERROR",
    "message": "Failed to retrieve list of resources",
    "tracking": "e61d7830-ec2f-4c7e-91fc-4cc3bef19865"
  },
  "data": null
}
```

:::

<hr />

### List Game Items <Badge text="Requires authentication" type="warning"/>

GET `/api/southbound/games/{uuid}/items`

Retrieve the items of a game with the prices for your account. Use `id` as `item_id` in [Create Order](#create-order).

::: details Headers

| Header        | Type   | Required | Description  |
| ------------- | ------ | -------- | ------------ |
| Authorization | string | yes      | Bearer token |
| X-Signature   | string | yes      | Signature    |

:::

::: details URL Parameters

| Parameter | Type   | Required | Description |
| --------- | ------ | -------- | ----------- |
| uuid      | string | yes      | Game ID     |

:::

::: details Response Fields

| Field | Type  | Description                       |
| ----- | ----- | --------------------------------- |
| data  | array | List of [`Game Item`](#game-item) |

:::

::: code-group

```json [200]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": [
    {
      "type": "game_item",
      "id": 1,
      "name": "Nyan Berry * 40",
      "channels": [
        {
          "channel_name": "OOC",
          "channel_slug": "ooc",
          "currency": "OOC",
          "base_price": "5.00",
          "base_price_cents": 500
        }
      ]
    }
  ]
}
```

```json [404]
{
  "status": "error",
  "code": 404,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Resource not found"
  },
  "data": null
}
```

```json [500]
{
  "status": "error",
  "code": 500,
  "error": {
    "code": "LIST_ERROR",
    "message": "Failed to retrieve list of resources",
    "tracking": "e61d7830-ec2f-4c7e-91fc-4cc3bef19865"
  },
  "data": null
}
```

:::

<hr />

### List Game Characters <Badge text="Requires authentication" type="warning"/>

GET `/api/southbound/games/{uuid}/characters`

This endpoint has two uses:

- **Role list games (types D and E):** returns the player's characters. This step is required before [Create Order](#create-order).
- **All other games (types A, B and C):** only checks the player information. A `200` response with an empty list means the player was accepted. This step is optional, because Create Order checks the player again for these games.

::: details Headers

| Header        | Type   | Required | Description  |
| ------------- | ------ | -------- | ------------ |
| Authorization | string | yes      | Bearer token |
| X-Signature   | string | yes      | Signature    |

:::

::: details URL Parameters

| Parameter | Type   | Required | Description |
| --------- | ------ | -------- | ----------- |
| uuid      | string | yes      | Game ID     |

:::

::: details Query Parameters

| Game type | Required parameters |
| --------- | ------------------- |
| A, B, C   | Every name in `fields`, for example `user_id` and `server` |
| D         | `user_id` (`account_id` for X-Samkok) |
| E         | `account_id` and `server_id` |

`user_id` and `account_id` are interchangeable on this endpoint.

```
Type A: /api/southbound/games/{uuid}/characters?user_id=1234567890
Type B: /api/southbound/games/{uuid}/characters?server=1234&user_id=123456789
Type C: /api/southbound/games/{uuid}/characters?server_id=Asia&user_id=123456789
Type D: /api/southbound/games/{uuid}/characters?user_id=733000000000001
Type E: /api/southbound/games/{uuid}/characters?account_id=SampleKnight&server_id=365
```

:::

::: warning
Sort the query parameters by name (A to Z) when you calculate the signature. See [Signing Requests](/guide/signing-requests.md#request-without-payload).
:::

::: details Response Fields

| Field | Type  | Description                                 |
| ----- | ----- | ------------------------------------------- |
| data  | array | List of [`Game Character`](#game-character) |

:::

How to read the result:

| Response | Types A, B, C | Types D, E |
| -------- | ------------- | ---------- |
| `200` with characters | - | Let the player choose one |
| `200` with an empty list | Player accepted | No character found. Do not create the order |
| `404` | Player not found | - |
| `500` `LIST_ERROR` | A required parameter is missing, the player was rejected, or the game is unavailable | Same |

::: code-group

```json [200 - Type D]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": [
    {
      "type": "game_character",
      "id": "2820000000000000001",
      "name": "SampleHero",
      "server_id": "10001",
      "server_name": "神魔之戰",
      "level": 259
    },
    {
      "type": "game_character",
      "id": "2820000000000000002",
      "name": "SampleMage",
      "server_id": "10002",
      "server_name": "天外飛仙",
      "level": 87
    }
  ]
}
```

```json [200 - Type E]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": [
    {
      "type": "game_character",
      "id": "1690000000000000001",
      "name": "SampleKnight",
      "user_id": "172000000000000001",
      "server_id": "365",
      "server_name": "Asgard-1",
      "level": "527"
    }
  ]
}
```

```json [200 - Types A, B, C]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": []
}
```

```json [404]
{
  "status": "error",
  "code": 404,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Resource not found"
  },
  "data": null
}
```

```json [500]
{
  "status": "error",
  "code": 500,
  "error": {
    "code": "LIST_ERROR",
    "message": "Failed to retrieve list of resources",
    "tracking": "e61d7830-ec2f-4c7e-91fc-4cc3bef19865"
  },
  "data": null
}
```

:::

<hr />

### Create Order <Badge text="Requires authentication" type="warning"/>

POST `/api/southbound/orders`

Create a new order. The price is reserved from your available balance, but your wallet is not charged until you call [Confirm Order](#confirm-order).

::: details Headers

| Header        | Type   | Required | Description  |
| ------------- | ------ | -------- | ------------ |
| Authorization | string | yes      | Bearer token |
| X-Signature   | string | yes      | Signature    |

:::

::: details Body Parameters

| Parameter       | Type    | Required | Description |
| --------------- | ------- | -------- | ----------- |
| game_id         | string  | yes      | Game UUID |
| item_id         | integer | yes      | Game item ID |
| user_id         | string  | yes      | Player's game account ID |
| server          | string  | type B   | Zone ID |
| server_id       | string  | types C, D, E | Game server ID |
| server_name     | string  | no       | Game server name, for types D and E |
| character_id    | string  | types D, E | Game character ID |
| character_name  | string  | types D, E | Game character name |
| character_level | integer | no       | Game character level, for types D and E |
| voucher         | string  | no       | Voucher code |

See [Player Fields and Role List](#player-fields-and-role-list) for the type of each game.

:::

::: tip
Send IDs as strings. Character IDs can have 19 digits, and many languages lose digits when they are handled as numbers.
:::

::: code-group

```json [Type A - User ID]
{
  "game_id": "01a08fc8-7a79-7212-a812-8fdb1d94c7b3",
  "item_id": 2376,
  "user_id": "1234567890"
}
```

```json [Type B - Zone ID]
{
  "game_id": "01a18acd-231b-7203-9218-bf41280322db",
  "item_id": 6284,
  "user_id": "123456789",
  "server": "1234"
}
```

```json [Type C - Server]
{
  "game_id": "01a08fc8-98ef-731a-af63-d775f62ace54",
  "item_id": 3517,
  "user_id": "123456789",
  "server_id": "Asia"
}
```

```json [Types D, E - Role list]
{
  "game_id": "9cdef7c4-f75e-4cb2-b863-58ea9387d637",
  "item_id": 41,
  "user_id": "733000000000001",
  "server_id": "10001",
  "server_name": "神魔之戰",
  "character_id": "2820000000000000001",
  "character_name": "SampleHero",
  "character_level": 259
}
```

:::

::: details Response Fields

| Field | Type   | Description                     |
| ----- | ------ | ------------------------------- |
| data  | object | [`Order Object`](#order-object) |

:::

::: code-group

```json [201 - Types A, B, C]
{
  "status": "success",
  "code": 201,
  "error": null,
  "data": {
    "type": "order",
    "id": "01HXRPFZH66P5M21ET3PMJ9T62",
    "game": "Free Fire SGMY",
    "character_id": "",
    "character_name": "",
    "item": "Less is More 1",
    "status": "pending",
    "total_price": "OOC 5.00",
    "transaction": {
      "type": "transaction",
      "id": "01HXRPFZH8XNETP75TYBC1M42J",
      "currency": "OOC",
      "amount": "5.00",
      "status": "new"
    }
  }
}
```

```json [201 - Types D, E]
{
  "status": "success",
  "code": 201,
  "error": null,
  "data": {
    "type": "order",
    "id": "01HXRPFZH66P5M21ET3PMJ9T62",
    "game": "完美世界W",
    "character_id": "2820000000000000001",
    "character_name": "SampleHero",
    "item": "4999諸神幣+回饋328綁元",
    "status": "pending",
    "total_price": "OOC 5.00",
    "transaction": {
      "type": "transaction",
      "id": "01HXRPFZH8XNETP75TYBC1M42J",
      "currency": "OOC",
      "amount": "5.00",
      "status": "new"
    }
  }
}
```

```json [422 - Missing field]
{
  "status": "error",
  "code": 422,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The server field is required.",
    "errors": {
      "server": "The server field is required."
    }
  },
  "data": null
}
```

```json [422 - Invalid player]
{
  "status": "error",
  "code": 422,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid player information",
    "errors": {
      "user_id": "Invalid player information"
    }
  },
  "data": null
}
```

```json [400]
{
  "status": "error",
  "code": 400,
  "error": {
    "code": "INSUFFICIENT_FUNDS",
    "message": "Insufficient funds"
  },
  "data": null
}
```

```json [500]
{
  "status": "error",
  "code": 500,
  "error": {
    "code": "PAYMENT_ERROR",
    "message": "Payment error",
    "tracking": "ae24e2a6-47ea-49b5-abd4-c83ca91aab03"
  },
  "data": null
}
```

:::

A `422` response with `"game": "Access denied"` means the game is not enabled for your account.

<hr />

### Get Order <Badge text="Requires authentication" type="warning"/>

GET `/api/southbound/orders/{order_id}`

Retrieve details of a specific order.

::: details Headers

| Header        | Type   | Required | Description  |
| ------------- | ------ | -------- | ------------ |
| Authorization | string | yes      | Bearer token |
| X-Signature   | string | yes      | Signature    |

:::

::: details URL Parameters

| Parameter | Type   | Required | Description |
| --------- | ------ | -------- | ----------- |
| order_id  | string | yes      | Order ID    |

:::

::: details Response Fields

| Field | Type   | Description                     |
| ----- | ------ | ------------------------------- |
| order | object | [`Order Object`](#order-object) |

:::

::: code-group

```json [200]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": {
    "type": "order",
    "id": "01HXRPFZH66P5M21ET3PMJ9T62",
    "game": "Ragnarok Origin Global",
    "character_id": "TDAF95XM",
    "character_name": "John Doe",
    "item": "Nyan Berry * 40",
    "status": "new",
    "total_price": "OOC 4.60",
    "transaction": {
      "type": "transaction",
      "id": "01HXRPFZH8XNETP75TYBC1M42J",
      "currency": "OOC",
      "amount": "4.60",
      "status": "new"
    }
  }
}
```

```json [404]
{
  "status": "error",
  "code": 404,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Resource not found"
  },
  "data": null
}
```

```json [500]
{
  "status": "error",
  "code": 500,
  "error": {
    "code": "SHOW_ERROR",
    "message": "Failed to retrieve resource",
    "tracking": "01cf630e-7f9c-49a3-badd-238ea7da7a72"
  },
  "data": null
}
```

:::

<hr />

### Confirm Order <Badge text="Requires authentication" type="warning"/>

POST `/api/southbound/transactions/{transaction_id}`

Charge your wallet and send the top-up. Use `transaction.id` from [Create Order](#create-order), not the order ID.

The order can stay `pending` while the top-up is processed. Call [Get Order](#get-order) until `status` is `completed` or `cancelled`.

::: warning
If this request returns an error or times out, call [Get Order](#get-order) and check `transaction.status` before you try again. Confirming a paid transaction again returns `PAYMENT_ERROR`.
:::

::: details Headers

| Header        | Type   | Required | Description  |
| ------------- | ------ | -------- | ------------ |
| Authorization | string | yes      | Bearer token |
| X-Signature   | string | yes      | Signature    |

:::

::: details URL Parameters

| Parameter      | Type   | Required | Description    |
| -------------- | ------ | -------- | -------------- |
| transaction_id | string | yes      | Transaction ID |

:::

::: details Response Fields

| Field | Type   | Description                     |
| ----- | ------ | ------------------------------- |
| order | object | [`Order Object`](#order-object) |

:::

::: code-group

```json [200]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": {
    "type": "order",
    "id": "01HXRPFZH66P5M21ET3PMJ9T62",
    "game": "Ragnarok Origin Global",
    "character_id": "TDAF95XM",
    "character_name": "John Doe",
    "item": "Nyan Berry * 40",
    "status": "completed",
    "total_price": "OOC 4.60",
    "transaction": {
      "type": "transaction",
      "id": "01HXRPFZH8XNETP75TYBC1M42J",
      "currency": "OOC",
      "amount": "4.60",
      "status": "paid",
      "paid_at": "2024-05-13 18:05:48"
    }
  }
}
```

```json [404]
{
  "status": "error",
  "code": 404,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Resource not found"
  },
  "data": null
}
```

```json [500]
{
  "status": "error",
  "code": 500,
  "error": {
    "code": "PAYMENT_ERROR",
    "message": "Payment error",
    "tracking": "ae24e2a6-47ea-49b5-abd4-c83ca91aab03"
  },
  "data": null
}
```

:::

<hr />

### Get Wallet Balance <Badge text="Requires authentication" type="warning"/>

GET `/api/southbound/wallet/balance`

Retrieve current wallet balance.

::: details Headers

| Header        | Type   | Required | Description  |
| ------------- | ------ | -------- | ------------ |
| Authorization | string | yes      | Bearer token |
| X-Signature   | string | yes      | Signature    |

:::

::: details Response Fields

| Field | Type   | Description                         |
| ----- | ------ | ----------------------------------- |
| data  | object | [`Wallet Balance`](#wallet-balance) |

:::

::: code-group

```json [200]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": {
    "type": "wallet_balance",
    "id": "2c89c94c-efdc-4faa-b21a-7b0074f7acd5",
    "currency": "OOC",
    "value_cents": 4500
  }
}
```

```json [404]
{
  "status": "error",
  "code": 404,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Resource not found"
  },
  "data": null
}
```

```json [500]
{
  "status": "error",
  "code": 500,
  "error": {
    "code": "SHOW_ERROR",
    "message": "Failed to retrieve resource",
    "tracking": "01cf630e-7f9c-49a3-badd-238ea7da7a72"
  },
  "data": null
}
```

:::

<hr />

### Get Payment <Badge text="Requires authentication" type="warning"/>

GET `/api/southbound/payment/{ulid}`

Retrieve details of a specific payment transaction.

::: details Headers

| Header        | Type   | Required | Description  |
| ------------- | ------ | -------- | ------------ |
| Authorization | string | yes      | Bearer token |
| X-Signature   | string | yes      | Signature    |

:::

::: details Response Fields

| Field | Type   | Description                              |
| ----- | ------ |------------------------------------------|
| data  | object | [`Payment Transaction`](#payment-transaction) |

:::

::: code-group

```json [200]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": {
    "type": "payment_transaction",
    "payment_transaction_id": "01KYP3Q4YZYGKPYKZMM96QZ02Y",
    "reference": "ef6089e6264f411c94da173967643ae5",
    "game_name": "ragnarok-origin-classic",
    "item_price_currency": "MYR",
    "item_price_amount": 7340,
    "payment_channel": "OOC_ID",
    "amount_cents": 9828,
    "currency": "OOC",
    "title": "Ragnarok Origin Classic",
    "description": "Ragnarok Origin Classic",
    "item_code": "com.gravity.rooc.official.m1",
    "status": "created",
    "has_sufficient_funds": true
  }
}
```

```json [404]
{
  "status": "error",
  "code": 404,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Resource not found"
  },
  "data": null
}
```

```json [500]
{
  "status": "error",
  "code": 500,
  "error": {
    "code": "SHOW_ERROR",
    "message": "Failed to retrieve resource",
    "tracking": "01cf630e-7f9c-49a3-badd-238ea7da7a72"
  },
  "data": null
}
```

:::

<hr />

### Confirm Payment <Badge text="Requires authentication" type="warning"/>

POST `/api/southbound/payment/{ulid}/confirm`

Confirm payment transaction via payment transaction ULID.

::: details Headers

| Header        | Type   | Required | Description  |
| ------------- | ------ | -------- | ------------ |
| Authorization | string | yes      | Bearer token |
| X-Signature   | string | yes      | Signature    |

:::

::: details Response Fields

| Field | Type   | Description                                   |
| ----- | ------ |-----------------------------------------------|
| data  | object | [`Payment Transaction`](#payment-transaction) |

:::

::: code-group

```json [200]
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": {
    "type": "payment_transaction",
    "payment_transaction_id": "01KYP0C3T429YXTJC9FRX5266G",
    "reference": "1785297482090",
    "game_name": "ragnarok-m-classic",
    "item_price_currency": "MYR",
    "item_price_amount": 1320,
    "payment_channel": "OOC_ID",
    "amount_cents": 1756,
    "currency": "OOC",
    "title": "Nyan Berry Pack (24,000)",
    "description": "Ragnarok",
    "item_code": "roo-item-246",
    "status": "paid",
    "has_sufficient_funds": null
  }
}
```

```json [404]
{
  "status": "error",
  "code": 404,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Resource not found"
  },
  "data": null
}
```

```json [500]
{
  "status": "error",
  "code": 500,
  "error": {
    "code": "SHOW_ERROR",
    "message": "Failed to retrieve resource",
    "tracking": "01cf630e-7f9c-49a3-badd-238ea7da7a72"
  },
  "data": null
}
```

:::

## Response Objects

### Game Object

| Field     | Type   | Description |
| --------- | ------ | ----------- |
| type      | string | Object type |
| id        | string | Game ID     |
| slug      | string | Game slug   |
| name      | string | Game name   |
| image     | string | Game image URL |
| thumbnail | string | Game thumbnail URL |
| fields    | array  | Player field names. Only returned by [Show Game Info](#show-game-info) |

Example object:

```json
{
  "type": "game",
  "id": "01a18acd-231b-7203-9218-bf41280322db",
  "slug": "mlbb-sgmy",
  "name": "Mobile Legends SG/MY",
  "image": "https://games.oneone.com/storage/games/mobile-legends.png",
  "thumbnail": "https://games.oneone.com/storage/games/mobile-legends-thumbnail.png",
  "fields": ["user_id", "server"]
}
```

### Game Server

| Field | Type   | Description |
| ----- | ------ | ----------- |
| type  | string | Object type |
| id    | string | Server ID   |
| name  | string | Server name |

Example object:

```json
{
  "type": "game_server",
  "id": "246",
  "name": "Prontera"
}
```

### Game Item

| Field    | Type   | Description                                       |
| -------- | ------ | ------------------------------------------------- |
| type     | string | Object type                                       |
| id       | integer | Item ID                                          |
| name     | string | Item name                                         |
| channels | array  | List of [`Game Item Channel`](#game-item-channel) |

Example object:

```json
{
  "type": "game_item",
  "id": 1,
  "name": "Nyan Berry * 40",
  "channels": [
    {
      "channel_name": "OOC",
      "channel_slug": "ooc",
      "currency": "OOC",
      "base_price": "5.00",
      "base_price_cents": 500
    }
  ]
}
```

### Game Item Channel

| Field        | Type   | Description  |
| ------------ | ------ | ------------ |
| channel_name | string | Channel name |
| channel_slug | string | Channel slug |
| currency     | string | Currency     |
| base_price   | string | Base price   |
| base_price_cents | integer | Base price in cents |

Example object:

```json
{
  "channel_name": "OOC",
  "channel_slug": "ooc",
  "currency": "OOC",
  "base_price": "5.00",
  "base_price_cents": 500
}
```

### Game Character

| Field | Type   | Description    |
| ----- | ------ | -------------- |
| type  | string | Object type    |
| id    | string | Character ID. Send as `character_id` |
| name  | string | Character name. Send as `character_name` |
| user_id | string | Only for some games. Send as `user_id` |
| server_id | string | When available. Send as `server_id` |
| server_name | string | When available. Send as `server_name` |
| level | integer or string | When available. Send as `character_level` |

Example object:

```json
{
  "type": "game_character",
  "id": "2820000000000000001",
  "name": "SampleHero",
  "server_id": "10001",
  "server_name": "神魔之戰",
  "level": 259
}
```

### Order Object

| Field          | Type   | Description         |
| -------------- | ------ | ------------------- |
| type           | string | Object type         |
| id             | string | Order ID            |
| game           | string | Game name           |
| character_id   | string | Game character ID. Empty when the game has no role list |
| character_name | string | Game character name. Empty when the game has no role list |
| item           | string | Item name           |
| status         | string | Order status, can be `new`, `pending`, `completed`, `cancelled` |
| total_price    | string | Total price         |
| completed_at   | string | Completion date. Only present when completed |
| transaction    | object | Transaction object  |

```json
{
  "type": "order",
  "id": "01HXGW60DRASC3EBSP8BE4T42Y",
  "game": "Ragnarok Origin Global",
  "character_id": "2468",
  "character_name": "Joh",
  "item": "Nyan Berry * 40",
  "status": "new",
  "total_price": "OOC 4.60",
  "transaction": {
    "type": "transaction",
    "id": "01HXGW60DV97K33QDG44BF8KWM",
    "currency": "OOC",
    "amount": "4.60",
    "status": "new"
  }
}
```

### Transaction Object

| Field   | Type   | Description        |
| ------- | ------ | ------------------ |
| type    | string | Object type        |
| id      | string | Transaction ID     |
| currency  | string | Transaction currency |
| amount  | string | Transaction amount |
| status  | string | Transaction status, can be `new`, `pending`, `paid`, `failed` |
| paid_at | string | Payment date       |

Example object:

```json
{
  "type": "transaction",
  "id": "01HXGW60DV97K33QDG44BF8KWM",
  "currency": "OOC",
  "amount": "5.00",
  "status": "new"
}
```

### Wallet Balance

| Field       | Type    | Description             |
| ----------- | ------- | ----------------------- |
| type        | string  | Object type             |
| id          | string  | Wallet ID               |
| currency    | string  | Currency                |
| value_cents | integer | Balance amount in cents |

```json
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": {
    "type": "wallet_balance",
    "id": "2c89c94c-efdc-4faa-b21a-7b0074f7acd5",
    "currency": "OOC",
    "value_cents": 4500
  }
}
```

### Payment Transaction

| Field                  | Type             | Description                                                                             |
|------------------------|------------------|-----------------------------------------------------------------------------------------|
| type                   | string           | Object type                                                                             |
| payment_transaction_id | string           | Payment transaction ID                                                                  |
| reference              | string           | Merchant transaction ID                                                                 |
| game_name              | string           | Game name                                                                               |
| item_price_currency    | string           | Currency of the game item price                                                         |
| item_price_amount      | integer          | Game item price amount                                                                  |
| payment_channel        | string           | Payment channel                                                                         |
| amount_cents           | integer          | Payment amount in the payment currency's smallest unit                                  |
| currency               | string           | Payment currency                                                                        |
| title                  | string           | Game item title                                                                         |
| description            | string           | Game item description                                                                   |
| item_code              | string           | Game item code                                                                          |
| status                 | string           | Payment status: `created`, `pending`, `paid`, `cancelled`, `failed`, or `expired`       |
| has_sufficient_funds   | boolean or null  | Whether sufficient funds are available; `null` when the value is no longer applicable  |


```json
{
  "status": "success",
  "code": 200,
  "error": null,
  "data": {
    "type": "payment_transaction",
    "payment_transaction_id": "01KYP0C3T429YXTJC9FRX5266G",
    "reference": "1785297482090",
    "game_name": "ragnarok-m-classic",
    "item_price_currency": "MYR",
    "item_price_amount": 1320,
    "payment_channel": "OOC_ID",
    "amount_cents": 1756,
    "currency": "OOC",
    "title": "Nyan Berry Pack (24,000)",
    "description": "Ragnarok",
    "item_code": "roo-item-246",
    "status": "paid",
    "has_sufficient_funds": null
  }
}
```
