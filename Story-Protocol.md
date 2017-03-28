# Table of Contents

* [Create](#action-create) — Create new stories
* [Add](#action-add) — Add objects to a story
* [Edit](#action-edit) — Edit objects within a story
* [Set](#action-set) — Set objects within a story
* [Get](#action-get) — Retrieve objects from a story
* [Delete](#action-delete) — Delete story-related objects
* [Move] (#action-move) — Move sections around

| Action | Description |
|--------|-------------|
| [`create_story`](#create_story) | Create a new [story](story) for the current user. |
| [`add_preceding_subsection`](#add_preceding_subsection) | Add a [subsection](section) to the front of another section. |
| [`add_inner_subsection`](#add_inner_subsection) | Add a [subsection](section) to the middle of another section. |
| [`add_succeeding_subsection`](#add_succeeding_subsection) | Add a [subsection](section) to the end of another section. |
| [`add_paragraph`](#add_paragraph) | Add a [paragraph](section#paragraph) to an existing [section](section). |
| [`add_bookmark`](#add_bookmark) | Add a bookmark to a [story](story). |
| [`edit_story`](#edit_story) | Modify an existing [story](story). |
| [`edit_paragraph`](#edit_paragraph) | Modify an existing [paragraph](section#paragraph). |
| [`edit_section_title`](#edit_section_title) | Edit the title of an existing [section](section). |
| [`edit_bookmark`](#edit_bookmark) | Modify an existing bookmark. |
| [`set_note`](#set_note) | Edit a note for a [paragraph](section#paragraph). |
| [`get_story_information`](#get_story_information) | Get information about a [story](story). |
| [`get_story_bookmarks`](#get_story_bookmarks) | Get the bookmarks for a [story](story). |
| [`get_story_hierarchy`](#get_story_hierarchy) | Get a recursive hierarchy of a [story](story). |
| [`get_section_hierarchy`](#get_section_hierarchy) | Get a recursive hierarchy of a [section](section). |
| [`get_section_content`](#get_section_content) | Get the content of a [section](section). |
| [`delete_story`](#delete_story) | Delete the entirety of a [story](story). |
| [`delete_section`](#delete_section) | Delete the entirety of a [section](section). |
| [`delete_paragraph`](#delete_paragraph) | Delete the entirety of a [paragraph](section#paragraph). |
| [`delete_note`](#delete_note) | Delete the note associated with a [paragraph](section#paragraph). |
| [`delete_bookmark`](#delete_bookmark) | Delete an existing bookmark. |
| [`move_subsection_as_preceding`](#move_subsection_as_preceding) | Move a section into another section as a preceding subsection. |
| [`move_subsection_as_inner`](#move_subsection_as_inner) | Move a section into another section as an inner subsection. |
| [`move_subsection_as_succeeding`](#move_subsection_as_succeeding) | Move a section into another section as a succeeding subsection. |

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
| `index` | `int` | Value will be null if the request did not have this field. |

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
| `index` | `int` | Value will be null if the request did not have this field. |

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

## add_bookmark

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"add_bookmark`` |
| `story_id` | `ObjectId` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |
| `name` | `string` |
| `index` | `int` | Optional field. |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"bookmark_added"` |
| `bookmark_id` | `ObjectId` |
| `story_id` | `ObjectId` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |
| `name` | `string` |
| `index` | `int` | Value will be null if the request did not have this field. |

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
| `action` | `"edit_bookmark"` |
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

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"set_note"` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |
| `note` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"note_updated"` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |
| `note` | `string` |

# Action: Get

## get_story_information

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_story_information"` |
| `story_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_story_information"` |
| `story_title` | `string` |
| `section_id` | `ObjectId` |
| `wiki_id` | `ObjectId` |
| `users` | `list[UserDescription]` | 

#### UserDescription

| Field | Value | Description |
|-------|-------|-------------|
| `user_id` | `ObjectId` |
| `name` | `string` |
| `access_level` | `{"owner" | "collaborator"}` | Description of each user's access level in the story. |

## get_story_bookmarks

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_story_bookmarks"` |
| `story_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_story_bookmarks"` |
| `bookmarks` | `BookmarkDescription` |

#### BookmarkDescription

| Field | Value | Description |
|-------|-------|-------------|
| `bookmark_id` | `ObjectId` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |
| `name` | `string` |

## get_story_hierarchy

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_story_hierarchy"` |
| `story_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_story_hieararchy"` |
| `hierarchy` | `SectionDescription` | 

#### SectionDescription

| Field | Value | Description |
|-------|-------|-------------|
| `title` | `string` |
| `section_id` | `ObjectId` |
| `preceding_subsections` | `list[SectionDescription]` |
| `inner_subsections` | `list[SectionDescription]` |
| `succeeding_subsections` | `list[SectionDescription]` |

## get_section_hierarchy

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_section_hierarchy"` |
| `section_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_section_hierarchy"` |
| `hierarchy` | `SectionDescription` | 

#### SectionDescription

| Field | Value | Description |
|-------|-------|-------------|
| `title` | `string` |
| `section_id` | `ObjectId` |
| `preceding_subsections` | `list[SectionDescription]` |
| `inner_subsections` | `list[SectionDescription]` |
| `succeeding_subsections` | `list[SectionDescription]` |

## get_section_content

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_section_content"` |
| `section_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_section_content"` |
| `content` | `list[ParagraphDescription]` |

#### ParagraphDescription

| Field | Value | Description |
|-------|-------|-------------|
| `paragraph_id` | `ObjectId` | 
| `text` | `string` |
| `note` | `{string | null}` | `string` if note has text, `null` otherwise. |

# Action: Delete

## delete_story

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_story"` |
| `story_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"story_deleted"` |
| `story_id` | `ObjectId` |

## delete_section

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_section"` |
| `section_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"section_deleted"` |
| `section_id` | `ObjectId` |

## delete_paragraph

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_paragraph"` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"paragraph_deleted"` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |

## delete_note

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_note"` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"note_deleted"` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |

## delete_bookmark

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_bookmark"` |
| `bookmark_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"bookmark_deleted"` |
| `bookmark_id` | `ObjectId` |

# Action: Move

## move_subsection_as_preceding

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"move_subsection_as_preceding"` |
| `section_id` | `ObjectId` |
| `to_parent_id` | `ObjectId` |
| `to_index` | `int` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"subsection_moved_as_preceding"` |
| `section_id` | `ObjectId` |
| `to_parent_id` | `ObjectId` |
| `to_index` | `int` |

## move_subsection_as_inner

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"move_subsection_as_inner"` |
| `section_id` | `ObjectId` |
| `to_parent_id` | `ObjectId` |
| `to_index` | `int` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"subsection_moved_as_inner"` |
| `section_id` | `ObjectId` |
| `to_parent_id` | `ObjectId` |
| `to_index` | `int` |

## move_subsection_as_succeeding

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"move_subsection_as_succeeding"` |
| `section_id` | `ObjectId` |
| `to_parent_id` | `ObjectId` |
| `to_index` | `int` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"subsection_moved_as_succeeding"` |
| `section_id` | `ObjectId` |
| `to_parent_id` | `ObjectId` |
| `to_index` | `int` |