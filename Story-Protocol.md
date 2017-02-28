# Table of Contents

* [Create](#action-create) — Create new stories
* [Add](#action-add) — Add objects to a story
* [Edit](#action-edit) — Edit objects within a story
* [Set](#action-set) — Set objects within a story
* [Get](#action-get) — Retrieve objects from a story
* [Delete](#action-delete) — Delete story-related objects

| Action | Description |
|--------|-------------|
| [`create_story`](#create_story) | Create a new [story](story) for the current user. |
| [`add_preceding_subsection`](#add_preceding_subsection) | Add a [subsection](section) to the front of another section. |
| [`add_inner_subsection`](#add_inner_subsection) | Add a [subsection](section) to the middle of another section. |
| [`add_succeeding_subsection`](#add_succeeding_subsection) | Add a [subsection](section) to the end of another section. |
| [`add_paragraph`](#add_paragraph) | Add a [paragraph](section#paragraph) to an existing [section](section). |
| [`edit_story`](#edit_story) | Modify an existing [wiki](wiki). |
| [`edit_paragraph`](#edit_paragraph) | Modify an existing [paragraph](section#paragraph). |
| [`edit_section_title`](#edit_section_title) | Edit the title of an existing [section](section). |
| [`edit_bookmark`](#edit_bookmark) | Modify an existing bookmark. |
| [`set_note`](#set_note) | Edit a note for a [paragraph](section#paragraph). |
| [`get_story_information`](#get_story_information) | Get information about a [story](story). |
| [`get_story_hierarchy`](#get_story_hierarchy) | Get a recursive hierarchy of a [story](story). |
| [`get_section_hierarchy`](#get_section_hierarchy) | Get a recursive hierarchy of a [section](section). |
| [`get_section_content`](#get_section_content) | Get the content of a [section](section). |
| [`delete_story`](#delete_story) | Delete the entirety of a [story](story). |
| [`delete_section`](#delete_section) | Delete the entirety of a [section](section). |
| [`delete_paragraph`](#delete_paragraph) | Delete the entirety of a [paragraph](section#paragraph). |
| [`delete_note`](#delete_note) | Delete the note associated with a [paragraph](section#paragraph). |

# Action: Create

## create_story

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"create_story"` |
| `title` | `string` |
| `wiki_id` | `ObjectId` |
| `summary` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `story_title` | `string` |
| `story_id` | `ObjectId` |
| `section_id` | `ObjectId` |
| `wiki_id` | `ObjectId` |
| `users` | `list[UserDescription]` | 

#### UserDescription

| Field | Value | Description |
|-------|-------|-------------|
| `user_id` | `ObjectId` |
| `name` | `string` |
| `access_level` | `{"owner" | "collaborator"}` | Description of each user's access level in the story. |

# Action: Add

## add_preceding_subsection

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"add_preceding_subsection"`` |
| `title` | `string` |
| `parent_id` | `ObjectId` |
| `index` | `int` | Optional field. |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"preceding_subsection_added"` |
| `section_id` | `ObjectId` |
| `title` | `string` |
| `parent_id` | `ObjectId` |
| `index` | `int` | Value will be null if the request did not have the `index` field. |

## add_inner_subsection

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"add_inner_subsection"`` |
| `title` | `string` |
| `parent_id` | `ObjectId` |
| `index` | `int` | Optional field. |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"inner_subsection_added"` |
| `section_id` | `ObjectId` |
| `title` | `string` |
| `parent_id` | `ObjectId` |
| `index` | `int` | Value will be null if the request did not have the `index` field. |

## add_succeeding_subsection

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"add_succeeding_subsection"`` |
| `title` | `string` |
| `parent_id` | `ObjectId` |
| `index` | `int` | Optional field. |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"succeeding_subsection_added"` |
| `section_id` | `ObjectId` |
| `title` | `string` |
| `parent_id` | `ObjectId` |
| `index` | `int` | Value will be null if the request did not have this field. |

## add_paragraph

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"add_paragraph"`` |
| `section_id` | `ObjectId` |
| `text` | `ObjectId` |
| `succeeding_paragraph_id` | `ObjectId` | Optional field. |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"paragraph_added"` |
| `paragraph_id` | `ObjectId` |
| `section_id` | `ObjectId` |
| `text` | `string` |
| `succeeding_paragraph_id` | `ObjectId` | Value will be null if the request did not have this field. |

# Action: Edit

## edit_story

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"edit_story"` |
| `story_id` | `ObjectId` |
| `update` | `UpdateDescription` | 

#### UpdateDescription

| Field | Value | Description |
|-------|-------|-------------|
| `update_type` | `"set_title"` |
| `title` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"story_updated"` |
| `story_id` | `ObjectId` |
| `update` | `UpdateDescription` | 


## edit_paragraph

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"edit_paragraph"` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |
| `update` | `UpdateDescription` |

#### UpdateDescription

| Field | Value | Description |
|-------|-------|-------------|
| `update_type` | `"set_text"` |
| `text` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"paragraph_updated"` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |
| `update` | `UpdateDescription` |

## edit_section_title

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"edit_section_title"` |
| `section_id` | `ObjectId` |
| `new_title` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"section_title_updated"` |
| `section_id` | `ObjectId` |
| `new_title` | `string` |

## edit_bookmark

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `story_id` | `ObjectId` |
| `bookmark_id` | `ObjectId` |
| `update` | `UpdateDescription` |

#### UpdateDescription

| Field | Value | Description |
|-------|-------|-------------|
| `update_type` | `"set_name"` |
| `name` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"bookmark_updated"` |
| `story_id` | `ObjectId` |
| `bookmark_id` | `ObjectId` |
| `update` | `UpdateDescription` |

# Action: Set

## set_note

### Request

```json
{
  "message_id": 1,
  "action": "set_note",
  "section_id": "sec482",
  "paragraph_id": "para811",
  "note": "This is where John first meets Frank."
}
```

### Response

Note: This will change.

```json
{
  "reply_to_id": 1
}
```

# Action: Get

## get_story_information

### Request

```json
{
  "message_id": 1,
  "action": "get_story_information",
  "story_id": "12345"
}
```

### Response

```json
{
  "reply_to_id": 1,
  "story_title": "Jurassic Park",
  "section_id": "zyx987",
  "wiki_id": "abcde",
  "users": [
    {
      "user_id": "a1b2c3",
      "name": "Michael Crichton",
      "access_level": "owner"
    }
  ]
}
```

## get_story_hierarchy

### Request

```json
{
  "message_id": 1,
  "action": "get_story_hierarchy",
  "story_id": "12345"
}
```

### Response

```json
{
  "reply_to_id": 1,
  "hierarchy": {
    "title": "Jurassic Park",
    "section_id": "zyx987",
    "preceding_subsections": [
      {
        "title": "Introduction",
        "section_id": "abc123",
        "preceding_subsections": [],
        "inner_subsections": [],
        "succeeding_subsections": []
      }
    ],
    "inner_subsections": [
      {
        "title": "Part 1",
        "section_id": "bcd765",
        "preceding_subsections": [],
        "inner_subsections": [
          {
            "title": "Chapter 1",
            "section_id": "cba321",
            "preceding_subsections": [],
            "inner_subsections": [],
            "succeeding_subsections": []
          },
          {
            "title": "Chapter 2",
            "section_id": "def456",
            "preceding_subsections": [],
            "inner_subsections": [],
            "succeeding_subsections": []
          }
        ],
        "succeeding_subsections": []
      }
    ],
    "succeeding_subsections": [
      {
        "title": "Afterword",
        "section_id": "ccbbaa332211",
        "preceding_subsections": [],
        "inner_subsections": [],
        "succeeding_subsections": []
      }
    ]
  }
}
```

## get_section_hierarchy

### Request

```json
{
  "message_id": 1,
  "action": "get_section_hierarchy",
  "section_id": "zyx987"
}
```

### Response

```json
{
  "reply_to_id": 1,
  "hierarchy": {
    "title": "Jurassic Park",
    "section_id": "zyx987",
    "preceding_subsections": [
      {
        "title": "Introduction",
        "section_id": "abc123",
        "preceding_subsections": [],
        "inner_subsections": [],
        "succeeding_subsections": []
      }
    ],
    "inner_subsections": [
      {
        "title": "Part 1",
        "section_id": "bcd765",
        "preceding_subsections": [],
        "inner_subsections": [
          {
            "title": "Chapter 1",
            "section_id": "cba321",
            "preceding_subsections": [],
            "inner_subsections": [],
            "succeeding_subsections": []
          },
          {
            "title": "Chapter 2",
            "section_id": "def456",
            "preceding_subsections": [],
            "inner_subsections": [],
            "succeeding_subsections": []
          }
        ],
        "succeeding_subsections": []
      }
    ],
    "succeeding_subsections": [
      {
        "title": "Afterword",
        "section_id": "ccbbaa332211",
        "preceding_subsections": [],
        "inner_subsections": [],
        "succeeding_subsections": []
      }
    ]
  }
}
```

## get_section_content

### Request

```json
{
  "message_id": 1,
  "action": "get_section_text",
  "section_id": "cba321"
}
```

### Response

```json
{
  "reply_to_id": 1,
  "content": [
    {
      "paragraph_id": "abc",
      "text": "Once upon a time, there lived a big dinosaur."
    },
    {
      "paragraph_id": "abcd",
      "text": "The dinosaur was sad."
    },
    {
      "paragraph_id": "abd",
      "text": "The end."
    }
  ]
}
```

# Action: Delete

## delete_story

### Request

```json
{
  "message_id": 1,
  "action": "delete_story",
  "story_id": "stry763"
}
```

### Response

```json
{
  "reply_to_id": 1,
  "event": "story_deleted"
}
```

## delete_section

### Request

```json
{
  "message_id": 1,
  "action": "delete_section",
  "section_id": "sec1823"
}
```

### Response

```json
{
  "reply_to_id": 1,
  "event": "section_deleted"
}
```

## delete_paragraph

### Request

```json
{
  "message_id": 1,
  "action": "delete_paragraph",
  "section_id": "sec180",
  "paragraph_id": "parg810"
}
```

### Response

```json
{
  "reply_to_id": 1,
  "event": "paragraph_deleted"
}
```

## delete_note

### Request

```json
{
  "message_id": 1,
  "action": "delete_note",
  "section_id": "sec777",
  "paragraph_id": "par10"
}
```

### Response

```json
{
  "reply_to_id": 1,
  "event": "note_deleted"
}
```