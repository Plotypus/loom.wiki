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

```json
{
  "message_id": 1,
  "action": "create_story",
  "title": "Jurassic Park",
  "wiki_id": "abcde",
  "summary": "A cautionary tale about genetic engineering, Jurassic Park presents the collapse of an amusement park showcasing genetically recreated dinosaurs to illustrate the mathematical concept of chaos theory and its real world implications."
}
```

### Response

```json
{
  "reply_to_id": 1,
  "story_title": "Jurassic Park",
  "story_id": "12345",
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

# Action: Add

## add_preceding_subsection

### Request

Note: `index` field is optional.

```json
{
  "message_id": 1,
  "action": "add_preceding_subsection",
  "title": "Introduction",
  "parent_id": "zyx987",
  "index": 0
}
```

### Response

```json
{
  "reply_to_id": 1,
  "section_id": "abc123"
}
```

## add_inner_subsection

### Request

Note: `index` field is optional.

```json
{
  "message_id": 1,
  "action": "add_inner_subsection",
  "title": "Part 1",
  "parent_id": "zyx987",
  "index": 0
}
```

### Response

```json
{
  "reply_to_id": 1,
  "section_id": "bcd765"
}
```

## add_succeeding_subsection

### Request

Note: `index` field is optional.

```json
{
  "message_id": 1,
  "action": "add_succeeding_subsection",
  "title": "Afterword",
  "parent_id": "zyx987",
  "index": 0
}
```

### Response

```json
{
  "reply_to_id": 1,
  "section_id": "ccbbaa332211"
}
```

## add_paragraph

### Request

Note: `succeeding_paragraph_id` field is optional.

```json
{
  "message_id": 1,
  "action": "add_paragraph",
  "section_id": "abc123",
  "text": "The dinosaurs roamed the land ...",
  "succeeding_paragraph_id": "abcdef"
}
```

### Response

Note: This will change.

```json
{
  "reply_to_id": 1,
  "paragraph_id": "abcc"
}
```

# Action: Edit

## edit_story

### Request

`update_type`: {"set_title"}

```json
{
  "message_id": 1,
  "action": "edit_story",
  "story_id": "stry23",
  "update": {
    "update_type": "set_title",
    "title": "New Story Title"
  }
}
```

### Response

NOTE: This will likely change.

```json
{
  "reply_to_id": 1
}
```

## edit_paragraph

### Request

`update_type`: {"set_text"}

```json
{
  "message_id": 1,
  "action": "edit_paragraph",
  "section_id": "abc123",
  "update": {
    "update_type": "set_text",
    "text": "The big dinosaurs roamed the land ..."
  },
  "paragraph_id": "abcdef"
}
```

### Response

Note: This will change.

```json
{
  "reply_to_id": 1
}
```

## edit_section_title

### Request

```json
{
    "message_id": 1,
    "action": "edit_section_title",
    "section_id": "abc123",
    "new_title": "Chapter 23"
}
```

### Response

Note: This will change.

```json
{
    "reply_to_id": 1
}
```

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