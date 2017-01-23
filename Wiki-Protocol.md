## Reference

| Action |
|--------|
| [`create_wiki`](#create_wiki) |
| [`add_segment`](#add_segment) |
| [`add_template_heading`](#add_template_heading) |
| [`add_page`](#add_page) |
| [`add_heading`](#add_heading) |
| [`edit_segment`](#edit_segment) |
| [`edit_page`](#edit_page) |
| [`edit_heading`](#edit_heading) |
| [`get_wiki_information`](#get_wiki_information) |
| [`get_wiki_hierarchy`](#get_wiki_hierarchy) |
| [`get_wiki_segment_hierarchy`](#get_wiki_segment_hierarchy) |
| [`get_wiki_segment`](#get_wiki_segment)
| [`get_wiki_page`](#get_wiki_page) |

### Wikis

#### create_wiki

**Request**:

```json
{
  "message_id": 1,
  "action": "create_wiki",
  "title": "Jurassic Park Wiki",
  "summary": "The wiki for the novel Jurassic Park."
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "wiki_title": "Jurassic Park Wiki",
  "segment_id": "efg456",
  "users": [
    {
      "user_id": "a1b2c3",
      "name": "Michael Crichton",
      "access_level": "owner"
    }
  ],
  "summary": "The wiki for the novel Jurassic Park."
}
```

#### add_segment

**Request**:

```json
{
  "message_id": 1,
  "action": "add_segment",
  "title": "Location",
  "parent_id": "efg456"
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "segment_id": "hjj136"
}
```

#### add_template_heading

**Request**:

```json
{
  "message_id": 1,
  "action": "add_template_heading",
  "title": "History",
  "segment_id": "hji136"
}
```

**Response**:

Note: This will change.

```json
{
  "reply_to_id": 1
}
```

#### add_page

**Request**:

```json
{
  "message_id": 1,
  "action": "add_page",
  "title": "Costa Rica",
  "parent_id": "hji136"
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "page_id": "123454321"
}
```

#### add_heading

**Request**:

Note: `index` field is optional.

```json
{
  "message_id": 1,
  "action": "add_heading",
  "title": "Background",
  "page_id": "123454321",
  "index": 0
}
```

**Response**:

Note: This will change.

```json
{
  "reply_to_id": 1
}
```

#### edit_segment

**Request**:

`update_type`: {"set_title"}

```json
{
  "message_id": 1,
  "action": "edit_segment",
  "segment_id": "hjj136",
  "update": {
    "update_type": "set_title",
    "title": "New segment title"
  }
}
```

**Response**

Note: This will change.

```json
{
  "reply_to_id": 1
}
```

#### edit_page

**Request**:

`update_type`: {"set_title"}

```json
{
  "message_id": 1,
  "action": "edit_page",
  "page_id": "123454321",
  "update": {
    "update_type": "set_title",
    "title": "Isla Nublar"
  }
}
```

**Response**

Note: This will change.

```json
{
  "reply_to_id": 1
}
```

#### edit_heading

**Request**:

`update_type`: {"set_title" | "set_text"}

```json
{
  "message_id": 1,
  "action": "edit_heading",
  "page_id": "123454321",
  "heading_title": "Background",
  "update": {
    "update_type": "set_text",
    "text": "Earth was once cold."
  }
}
```

**Response**

Note: This will change.

```json
{
  "reply_to_id": 1
}
```

#### get_wiki_information

**Request**:

```json
{
  "message_id": 1,
  "action": "get_wiki_information",
  "wiki_id": "abcde"
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "wiki_title": "Jurassic Park Wiki",
  "segment_id": "efg456",
  "users": [
    {
      "user_id": "a1b2c3",
      "name": "Michael Crichton",
      "access_level": "owner"
    }
  ],
  "summary": "The wiki for the novel Jurassic Park."
}
```

#### get_wiki_hierarchy

**Request**

```json
{
  "message_id": 1,
  "action": "get_wiki_hierarchy",
  "wiki_id": "abcde"
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "hierarchy": {
    "title": "Jurassic Park Wiki",
    "segment_id": "efg456",
    "segments": [
      {
        "title": "Location",
        "segment_id": "hji136",
        "segments": [],
        "pages": [
          {
            "title": "Costa Rica",
            "page_id": "123454321"
          },
          {
            "title": "Jurassic Park",
            "page_id": "543212345"
          }
        ]
      }
    ],
    "pages": []
  }
}
```

#### get_wiki_segment_hierarchy

**Request**:

```json
{
  "message_id": 1,
  "action": "get_wiki_segment_hierarchy",
  "segment_id": "efg456"
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "hierarchy": {
    "title": "Jurassic Park Wiki",
    "segment_id": "efg456",
    "segments": [
      {
        "title": "Location",
        "segment_id": "hji136",
        "segments": [],
        "pages": [
          {
            "title": "Costa Rica",
            "page_id": "123454321"
          },
          {
            "title": "Jurassic Park",
            "page_id": "543212345"
          }
        ]
      }
    ],
    "pages": []
  }
}
```

#### get_wiki_segment

**Request**:

```json
{
  "message_id": 1,
  "action": "get_wiki_segment",
  "segment_id": "hji136"
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "title": "Character",
  "segments": [],
  "pages": [
    {
      "title": "Costa Rica",
      "page_id": "123454321"
    },
    {
      "title": "Jurassic Park",
      "page_id": "543212345"
    }
  ],
  "template_headings": [
    {
      "title": "Description",
      "text": "",
    },
    {
      "title": "History",
      "text": "",
    }
  ]
}
```

#### get_wiki_page

**Request**:

```json
{
  "message_id": 1,
  "action": "get_wiki_page",
  "page_id": "123454321"
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "title": "Costa Rica",
  "aliases": [],
  "references": [],
  "headings": [
    {
      "title": "Description",
      "text": "Costa Rica is a beautiful country.\n\nOr at least... it was."
    }
  ]
}
```
