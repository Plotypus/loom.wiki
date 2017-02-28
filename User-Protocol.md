# Table of Contents

* [Get](#action-get) — Get information about a user
* [Set](#action-set) — Set information about a user
* [Login](#action-login) — Change the state of the user to logged in

# Reference

| Action | Description |
|--------|-------------|
| [`get_user_preferences`](#get_user_preferences) | Retrieve preferences for the current user |
| [`get_user_stories`](#get_user_stories) | Retrieve a list of [stories](Story Protocol) for the current user |
| [`get_user_wikis`](#get_user_wikis) | Retrieve a list of [wikis](Wiki Protocol) for the current user |
| [`set_user_name`](#set_user_name) | Updates a user's name |
| [`set_user_email`](#set_user_email) | Updates a user's email |
| [`set_user_bio`](#set_user_bio) | Updates a user's bio |
| [`set_user_avatar`](#set_user_avatar) | TBD |
| [`set_user_story_position_context`](#set_user_story_position_context) | Specify the user's last location within a story |
| [`user_login`](#user_login) | Update the user's state to be logged in |

# Action: Get

## get_user_preferences

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | int |
| `action` | `"get_user_preferences"` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | int | Returns the `message_id` from the response. |
| `username` | string |
| `name` | string | 
| `email` | string |
| `bio` | string | 
| `avatar` | string | Base-64 encoded image |

```json
{
  "reply_to_id": 1,
  "username": "mcrichton42",
  "name": "Michael Crichton",
  "email": "m.crichton@email.com",
  "bio": "John Michael Crichton was an American best-selling author, screenwriter, film director, producer, and former physician best known for his work in the science fiction, medical fiction and thriller genres.",
  "avatar": "4AAQSkZJRgABAQEAyADIAAD//gBLRmlsZSBzb3VyY..."
}
```

## get_user_stories

### Request

```json
{
  "message_id": 1,
  "action": "get_user_stories"
}
```

### Response

```json
{
  "reply_to_id": 1,
  "stories": [
    {
      "story_id": "12345",
      "title": "Jurassic Park",
      "access_level": "owner",
      "position_context": null
    },
    {
      "story_id": "54321",
      "title": "The Hitchhiker's Guide to the Galaxy",
      "access_level": "collaborator",
      "position_context": {
        "section_id": "sec123",
        "paragraph_id": "par987"
      }
    }
  ]
}
```

## get_user_wikis

### Request

```json
{
  "message_id": 1,
  "action": "get_user_wikis"
}
```

### Response

```json
{
  "reply_to_id": 1,
  "wikis": [
    {
      "wiki_id": "abcde",
      "title": "Jurassic Park Wiki",
      "access_level": "owner"
    }
  ]
}
```

# Action: Set

## set_user_name

### Request

```json
{
  "message_id": 1,
  "action": "set_user_name",
  "name": "John Smith"
}
```

## set_user_email

### Request

```json
{
  "message_id": 1,
  "action": "set_user_email",
  "email": "john.smith@ger.us"
}
```

## set_user_bio

### Request

```json
{
  "message_id": 1,
  "action": "set_user_name",
  "bio": "John Smith is an aspiring author from Germany."
}
```

## set_user_avatar

### Request

TBD

## set_user_story_position_context

### Request

```json
{
  "message_id": 1,
  "action": "set_user_story_position_context",
  "story_id": "stor148",
  "position_context": {
    "section_id": "sec847",
    "paragraph_id": "par7817"
  }
}
```

# Action: Login

## user_login

### Request

```json
{
  "message_id": 1,
  "action": "user_login",
  "username": "blah",
  "password": "blah"
}
```

### Response

`event`: {"logged in", "denied"}

```json
{
  "reply_to_id": 1,
  "event": "logged in"
}
```