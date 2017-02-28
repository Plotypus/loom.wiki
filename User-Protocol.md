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
| `message_id` | `int` |
| `action` | `"get_user_preferences"` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the response. |
| `username` | `string` |
| `name` | `string` | 
| `email` | `string` |
| `bio` | `string` | 
| `avatar` | `string` | Base-64 encoded image |

## get_user_stories

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_user_stories"` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the response. |
| `stories` | `list[StoryDescription]` | 

#### StoryDescription

| Field | Value | Description |
|-------|-------|-------------|
| `story_id` | `ObjectId` |
| `title` | `string` |
| `access_level` | `{"owner" | "collaborator"}` | Description of user's access level to the story. |
| `position_context` | `Any` | We don't enforce a format, but we suggest the one below. |

##### PositionContext

| Field | Value | Description |
|-------|-------|-------------|
| `section_id` | `ObjectId` | 
| `paragraph_id` | `ObjectId` |


## get_user_wikis

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_user_wikis"` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the response. |
| `wikis` | `list[WikiDescription]` | 

#### WikiDescription

| Field | Value | Description |
|-------|-------|-------------|
| `wiki_id` | `ObjectId` |
| `title` | `string` |
| `access_level` | `{"owner" | "collaborator"}` | Description of user's access level to the wiki. |

# Action: Set

## set_user_name

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"set_user_name"` |
| `name` | `string` | 

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the response. |

## set_user_email

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"set_user_email"` |
| `email` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the response. |

## set_user_bio

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"set_user_bio"` |
| `bio` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the response. |

## set_user_avatar

### Request

TBD

## set_user_story_position_context

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"set_user_story_position_context"` |
| `story_id` | `ObjectId` |
| `position_context` | `Any` | We don't enforce a format, but we suggest the one below. |

#### PositionContext

| Field | Value | Description |
|-------|-------|-------------|
| `section_id` | `ObjectId` | 
| `paragraph_id` | `ObjectId` |

# Action: Login

## user_login

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"user_login"` |
| `username` | `string` |
| `password` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the response. |
| `event` | `{"logged_in" | "denied"}` 