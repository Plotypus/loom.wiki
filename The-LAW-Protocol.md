The Loom API for WebSockets ("The LAW") defines a protocol for establishing connection with the Loom backend server and manipulating user data to create stories and wikis within the Loom architecture. These pages describe that protocol in great detail to provide you (but mostly us) with comprehensive documentation.

## Reference

| Action |
|--------|
| [`get_user_preferences`](#get_user_preferences) |
| [`get_user_stories`](#get_user_stories) |
| [`get_user_wikis`](#get_user_wikis) |
| [`create_story`](#create_story) |
| [`add_preceding_subsection_at_index`](#add_preceding_subsection_at_index) |
| [`append_preceding_subsection`](#append_preceding_subsection) |
| [`add_inner_subsection_at_index`](#add_inner_subsection_at_index) |
| [`append_inner_subsection`](#append_inner_subsection) |
| [`add_succeeding_subsection_at_index`](#add_succeeding_subsection_at_index) |
| [`append_succeeding_subsection`](#append_succeeding_subsection) |
| [`add_paragraph_at_index_in_section`](#add_paragraph_at_index_in_section) |
| [`append_paragraph_in_section`](#append_paragraph_in_section) |
| [`edit_paragraph_in_section`](#edit_paragraph_in_section) |
| [`get_story_information`](#get_story_information) |
| [`get_story_hierarchy`](#get_story_hierarchy) |
| [`get_section_hierarchy`](#get_section_hierarchy) |
| [`get_section_content`](#get_section_content) |
| [`create_wiki`](#create_wiki) |
| [`add_segment`](#add_segment) |
| [`add_page`](#add_page) |
| [`get_wiki_information`](#get_wiki_information) |
| [`get_wiki_hierarchy`](#get_wiki_hierarchy) |
| [`get_wiki_segment_hierarchy`](#get_wiki_segment_hierarchy) |
| [`get_wiki_page`](#get_wiki_page) |
| [`create_link`](#create_link) |

### User Information

#### get_user_preferences

**Request**:

```json
{
  "message_id": 1,
  "action": "get_user_preferences"
}
```

**Response**:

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

#### get_user_stories

**Request**:

```json
{
  "message_id": 1,
  "action": "get_user_stories"
}
```

**Response**:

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

#### get_user_wikis

**Request**:

```json
{
  "message_id": 1,
  "action": "get_user_wikis"
}
```

**Response**:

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

### Stories

#### create_story

**Request**:

```json
{
  "message_id": 1,
  "action": "create_story",
  "title": "Jurassic Park",
  "wiki_id": "abcde",
  "summary": "A cautionary tale about genetic engineering, Jurassic Park presents the collapse of an amusement park showcasing genetically recreated dinosaurs to illustrate the mathematical concept of chaos theory and its real world implications."
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "story_title": "Jurassic Park",
  "access_level": "owner",
  "section_id": "zyx987",
  "wiki_id": "abcde",
  "users": [
    {
      "user_id": "a1b2c3",
      "name": "Michael Crichton",
      "access_level": "owner"
    }
  ],
  "summary": "A cautionary tale about genetic engineering, Jurassic Park presents the collapse of an amusement park showcasing genetically recreated dinosaurs to illustrate the mathematical concept of chaos theory and its real world implications."
}
```

#### add_preceding_subsection_at_index

**Request**:

```json
{
  "msesage_id": 1,
  "action": "add_preceding_subsection_at_index",
  "title": "Introduction",
  "to_parent": "zyx987",
  "index": 0
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "section_id": "abc123"
}
```

#### append_preceding_subsection

**Request**:

```json
{
  "msesage_id": 1,
  "action": "append_preceding_subsection",
  "title": "Introduction",
  "to_parent": "zyx987",
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "section_id": "abc123"
}
```

#### add_inner_subsection_at_index

**Request**:

```json
{
  "msesage_id": 1,
  "action": "add_inner_subsection_at_index",
  "title": "Part 1",
  "to_parent": "zyx987",
  "index": 0
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "section_id": "bcd765"
}
```

#### append_inner_subsection

**Request**:

```json
{
  "msesage_id": 1,
  "action": "append_inner_subsection",
  "title": "Part 1",
  "to_parent": "zyx987",
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "section_id": "abc123"
}
```

#### add_succeeding_subsection_at_index

**Request**:

```json
{
  "msesage_id": 1,
  "action": "add_succeeding_subsection_at_index",
  "title": "Afterword",
  "to_parent": "zyx987",
  "index": 0
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "section_id": "ccbbaa332211"
}
```

#### append_succeeding_subsection

**Request**:

```json
{
  "msesage_id": 1,
  "action": "append_succeeding_subsection",
  "title": "Afterword",
  "to_parent": "zyx987",
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "section_id": "abc123"
}
```

#### add_paragraph_at_index_in_section

**Request**

```json
{
  "message_id": 1,
  "action": "add_paragraph_at_index_in_section",
  "section_id": "abc123",
  "index": 3,
  "text": "The dinosaurs roamed the land ..."
}
```

**Response**

Note: This will change.

```json
{
  "reply_to_id": 1
}
```

#### append_paragraph_in_section

**Request**

```json
{
  "message_id": 1,
  "action": "append_paragraph_in_section",
  "section_id": "abc123",
  "text": "The dinosaurs still roamed the land ..."
}
```

**Response**

Note: This will change.

```json
{
  "reply_to_id": 1
}
```

#### edit_paragraph_in_section

**Request**

```json
{
  "message_id": 1,
  "action": "edit_paragraph_in_section",
  "section_id": "abc123",
  "paragraph": 0,
  "update": {
    "update_type": "replace",
    "text": "The big dinosaurs roamed the land ..."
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

#### get_story_information

**Request**:

```json
{
  "message_id": 1,
  "action": "get_story_information",
  "story_id": "12345"
}
```

**Response**:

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
  ],
  "summary": "A cautionary tale about genetic engineering, Jurassic Park presents the collapse of an amusement park showcasing genetically recreated dinosaurs to illustrate the mathematical concept of chaos theory and its real world implications."
}
```

#### get_story_hierarchy

**Request**:

```json
{
  "message_id": 1,
  "action": "get_story_hierarchy",
  "section_id": "12345"
}
```

**Response**:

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

#### get_section_hierarchy

**Request**:

```json
{
  "message_id": 1,
  "action": "get_section_hierarchy",
  "section_id": "zyx987"
}
```

**Response**:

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

#### get_section_content

**Request**:

```json
{
  "message_id": 1,
  "action": "get_section_text",
  "section_id": "cba321"
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "content": [
    {
       "text": "Once upon a time, there lived a big dinosaur."
    },
    {
      "text": "The dinosaur was sad."
    },
    {
      "text": "The end."
    }
  ]
}
```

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
  "to_parent": "efg456"
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "segment_id": "hjj136"
}
```

#### add_page

**Request**:

```json
{
  "message_id": 1,
  "action": "add_page",
  "title": "Costa Rica",
  "to_parent": "hji136"
}
```

**Response**:

```json
{
  "reply_to_id": 1,
  "page_id": "123454321"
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
      "content": [
        {
          "text": "Costa Rica is a beautiful country."
        },
        {
          "text": "Or at least... it was."
        }
      ]
    }
  ]
}
```
