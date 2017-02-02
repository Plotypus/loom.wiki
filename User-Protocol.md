# Table of Contents

* [Get](#action-get) — Get information about a user
* [Set](#action-set) - Set information about a user

# Reference

| Action | Description |
|--------|-------------|
| [`get_user_preferences`](#get_user_preferences) | Retrieve preferences for the current user |
| [`get_user_stories`](#get_user_stories) | Retrieve a list of [stories](Story Protocol) for the current user |
| [`get_user_wikis`](#get_user_wikis) | Retrieve a list of [wikis](Wiki Protocol) for the current user |
| [`set_user_name`](#set_user_name) | ... |
| [`set_user_email`](#set_user_email) | ... |
| [`set_user_bio`](#set_user_bio) | ... |
| [`set_user_avatar`](#set_user_avatar) | ... |

# Action: Get

## get_user_preferences

### Request

```json
{
  "message_id": 1,
  "action": "get_user_preferences"
}
```

### Response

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
      "access_level": "owner"
    },
    {
      "story_id": "54321",
      "title": "The Hitchhiker's Guide to the Galaxy",
      "access_level": "collaborator"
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

}
```

### Response

```json
{

}
```

## set_user_email

### Request

```json
{

}
```

### Response

```json
{

}
```

## set_user_bio

### Request

```json
{

}
```

### Response

```json
{

}
```

## set_user_avatar

### Request

```json
{

}
```

### Response

```json
{

}
```