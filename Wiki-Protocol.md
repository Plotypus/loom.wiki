# Table of Contents

* [Create](#action-create) — Instantiate new wikis
* [Add](#action-add) — Add objects to a wiki
* [Edit](#action-edit) — Modify objects within a wiki
* [Get](#action-get) — Retrieve objects from a wiki
* [Delete](#action-delete) — Delete wiki-related objects
* [Move](#action-move) — Move wiki-related objects around

# Reference

| Action | Description |
|--------|-------------|
| [`create_wiki`](#create_wiki) | Create a new [wiki](wiki) from scratch. |
| [`add_segment`](#add_segment) | Add a new [wiki segment](segment) to the wiki. |
| [`add_template_heading`](#add_template_heading) | Create a template for a heading in a [segment](segment). |
| [`add_page`](#add_page) | Create a new page inside a [wiki segment](segment). |
| [`add_heading`](#add_heading) | Add a specific heading to a [wiki page](page). |
| [`edit_wiki`](#edit_wiki) | Modify a [wiki](wiki). |
| [`edit_segment`](#edit_segment) | Modify a [wiki segment](segment). |
| [`edit_template_heading`](#edit_template_heading) | Modify a template_heading in a [wiki segment](segment). |
| [`edit_page`](#edit_page) | Modify a [wiki page](page). |
| [`edit_heading`](#edit_heading) | Modify a heading in a [wiki page](page). |
| [`get_wiki_information`](#get_wiki_information) | Get information about the [wiki](wiki). |
| [`get_wiki_alias_list`](#get_wiki_alias_list) | Get the list of aliases used by the [wiki](wiki). |
| [`get_wiki_hierarchy`](#get_wiki_hierarchy) | Get a recursive hierarchy of a [wiki](wiki). |
| [`get_wiki_segment_hierarchy`](#get_wiki_segment_hierarchy) | Get a recursive hierarchy from a [wiki segment](segment). |
| [`get_wiki_segment`](#get_wiki_segment) | Get information about a [wiki segment](segment). |
| [`get_wiki_page`](#get_wiki_page) | Get information about a [wiki page](page). |
| [`delete_wiki`](#delete_wiki) | TBD |
| [`delete_segment`](#delete_segment) | Delete the entirety of a [wiki segment](segment). |
| [`delete_template_heading`](#delete_template_heading) | Delete the entirety of a template heading in a [wiki segment](segment). |
| [`delete_page`](#delete_page) | Delete the entirety of a [wiki page](page). |
| [`delete_heading`](#delete_heading) | Delete the entirety of a [wiki heading](page#heading). |
| [`delete_alias`](#delete_alias) | Delete all uses of an [alias](alias). |
| [`move_segment`](#move_segment) | Move a segment around or to another segment. |
| [`move_template_heading`](#move_template_heading) | Move a template heading around in a segment. |
| [`move_page`](#move_page) | Move a page around or to another segment. |
| [`move_heading`](#move_heading) | Move a heading around in a page. |

# Action: Create

## create_wiki

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"create_wiki"` |
| `title` | `string` |
| `summary` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `wiki_title` | `string` |
| `wiki_id` | `ObjectId` |
| `segment_id` | `ObjectId` |
| `summary` | `string` |
| `users` | `list[UserDescription]` |

#### UserDescription

| Field | Value | Description |
|-------|-------|-------------|
| `user_id` | `ObjectId` |
| `name` | `string` |
| `access_level` | `{"owner" | "collaborator"}` | Description of each user's access level in the wiki. |

# Action: Add

## add_segment

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"add_segment"` |
| `title` | `string` |
| `parent_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"segment_added"` |
| `segment_id` | `ObjectId` |
| `title` | `string` |
| `parent_id` | `ObjectId` |

## add_template_heading

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"add_template_heading"` |
| `title` | `string` |
| `segment_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"template_heading_added"` |
| `title` | `string` |
| `segment_id` | `ObjectId` |

## add_page

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"add_page"` |
| `title` | `string` |
| `parent_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"page_added"` |
| `page_id` | `ObjectId` |
| `title` | `string` |
| `parent_id` | `ObjectId` |

## add_heading

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"add_heading"` |
| `title` | `string` |
| `page_id` | `ObjectId` |
| `index` | `int` | Optional field. |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"heading_added"` |
| `title` | `string` |
| `page_id` | `ObjectId` |
| `index` | `int` | Value will be null if the request did not have this field. |

# Action: Edit

## edit_wiki

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"edit_wiki"` |
| `wiki_id` | `ObjectId` |
| `update` | `UpdateDescription` |

#### UpdateDescription

| Field | Value | Description |
|-------|-------|-------------|
| `update_type` | `"set_title"` |
| `title` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"wiki_updated"` |
| `wiki_id` | `ObjectId` |
| `update` | `UpdateDescription` |

## edit_segment

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"edit_segment"` |
| `segment_id` | `ObjectId` |
| `update` | `UpdateDescription` |

#### UpdateDescription

| Field | Value | Description |
|-------|-------|-------------|
| `update_type` | `"set_title"` |
| `title` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"segment_updated"` |
| `segment_id` | `ObjectId` |
| `update` | `UpdateDescription` |

## edit_template_heading

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"edit_template_heading"` |
| `segment_id` | `ObjectId` |
| `template_heading_title` | `string` |
| `update` | `UpdateDescription` |

#### UpdateDescription

| Field | Value | Description |
|-------|-------|-------------|
| `update_type` | `{"set_title" | "set_text}` |
| `{title | text}` | `string` | Field name needs to correspond with the `update_type`. |

### Response

Note: This will change.

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"template_heading_updated"` |
| `segment_id` | `ObjectId` |
| `template_heading_title` | `string` |
| `update` | `UpdateDescription` |

## edit_page

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"edit_page"` |
| `page_id` | `ObjectId` |
| `update` | `UpdateDescription` |

#### UpdateDescription

| Field | Value | Description |
|-------|-------|-------------|
| `update_type` | `"set_title"` |
| `title` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"page_updated"` |
| `page_id` | `ObjectId` |
| `update` | `UpdateDescription` |

## edit_heading

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"edit_heading"` |
| `page_id` | `ObjectId` |
| `heading_title` | `string` |
| `update` | `UpdateDescription` |

#### UpdateDescription

| Field | Value | Description |
|-------|-------|-------------|
| `update_type` | `{"set_title" | "set_text}` |
| `{title | text}` | `string` | Field name needs to correspond with the `update_type`. |

### Response

Note: This will change.

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"heading_updated"` |
| `page_id` | `ObjectId` |
| `heading_title` | `string` |
| `update` | `UpdateDescription` |

# Action: Get

## get_wiki_information

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_wiki_information"` |
| `wiki_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_wiki_information"` |
| `wiki_title` | `string` |
| `segment_id` | `ObjectId` |
| `summary` | `string` |
| `users` | `list[UserDescription]` |

#### UserDescription

| Field | Value | Description |
|-------|-------|-------------|
| `user_id` | `ObjectId` |
| `name` | `string` |
| `access_level` | `{"owner" | "collaborator"}` | Description of each user's access level in the wiki. |

## get_wiki_alias_list

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_wiki_alias_list"` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_wiki_alias_list"` |
| `alias_list` | List[AliasDescription] |

#### AliasDescription

| Field | Value | Description |
|-------|-------|-------------|
| `alias_name` | `str` | The alias name that should appear in text. |
| `alias_id` | `ObjectId` | The ObjectId of the alias. |
| `page_id` | `ObjectId` | The ObjectId of the page that should be linked. |
| `link_ids` | `List[ObjectId]` | A list of LinkIds that should correspond to this alias. |
| `passive_links` | `List[PassiveLinkDescription]` | A list of PassiveLinks that should correspond to this alias. |

##### PassiveLinkDescription

| Field | Value | Description |
|-------|-------|-------------|
| `passive_link_id` | `ObjectId` | 
| `pending` | `bool` | False if the passive link has been rejected. |

## get_wiki_hierarchy

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_wiki_hierarchy"` |
| `wiki_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_wiki_hieararchy"` |
| `hierarchy` | `SegmentDescription` |
| `link_table` | `list[LinkDescription]` |

#### SegmentDescription

| Field | Value | Description |
|-------|-------|-------------|
| `title` | `string` |
| `segment_id` | `ObjectId` |
| `segments` | `list[SegmentDescription]` |
| `pages` | `list[PageDescription]` |

##### PageDescription

| Field | Value | Description |
|-------|-------|-------------|
| `title` | `string` |
| `page_id` | `ObjectId` |

#### LinkDescription

| Field | Value | Description |
|-------|-------|-------------|
| `link_id` | `ObjectId` |
| `name` | `string` |
| `page_id` | `ObjectId` |

## get_wiki_segment_hierarchy

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_wiki_segment_hierarchy"` |
| `segment_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_wiki_segment_hierarchy"` |
| `hierarchy` | `SegmentDescription` |
| `link_table` | `list[LinkDescription]` |

#### SegmentDescription

| Field | Value | Description |
|-------|-------|-------------|
| `title` | `string` |
| `segment_id` | `ObjectId` |
| `segments` | `list[SegmentDescription]` |
| `pages` | `list[PageDescription]` |

##### PageDescription

| Field | Value | Description |
|-------|-------|-------------|
| `title` | `string` |
| `page_id` | `ObjectId` |

#### LinkDescription

| Field | Value | Description |
|-------|-------|-------------|
| `link_id` | `ObjectId` |
| `name` | `string` |
| `page_id` | `ObjectId` |

## get_wiki_segment

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_wiki_segment"` |
| `segment_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_wiki_segment"` |
| `title` | `string` |
| `segments` | `list[SegmentDescription]` |
| `pages` | `list[PageDescription]` |
| `template_headings`| `list[TemplateHeadingDescription]` |

#### SegmentDescription

| Field | Value | Description |
|-------|-------|-------------|
| `title` | `string` |
| `segment_id` | `ObjectId` |

#### PageDescription

| Field | Value | Description |
|-------|-------|-------------|
| `title` | `string` |
| `page_id` | `ObjectId` |

#### TemplateHeadingDescription

| Field | Value | Description |
|-------|-------|-------------|
| `title` | `string` |
| `text` | `string` |

## get_wiki_page

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_wiki_page"` |
| `page_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_wiki_page"` |
| `title` | `string` |
| `aliases` | `dict` | Key: `string` -> Value: `ObjectId` |
| `references` | `list[ReferenceDescription]` |
| `headings` | `list[HeadingDescription]` |

#### ReferenceDescription

| Field | Value | Description |
|-------|-------|-------------|
| `link_id` | `ObjectId` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |
| `text` | `string` | Reference context. |

#### HeadingDescription

| Field | Value | Description |
|-------|-------|-------------|
| `title` | `string` |
| `text` | `string` |

# Action: Delete

## delete_wiki

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_wiki"` |
| `wiki_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"wiki_deleted"` |
| `wiki_id` | `ObjectId` |

## delete_segment

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_segment"` |
| `segment_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"segment_deleted"` |
| `segment_id` | `ObjectId` |

## delete_template_heading

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_template_heading"`
| `segment_id` | `ObjectId` |
| `template_heading_title` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"template_heading_deleted"` |
| `segment_id` | `ObjectId` |
| `template_heading_title` | `string` |

## delete_page

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_page"` |
| `page_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"page_deleted"` |
| `page_id` | `ObjectId` |

## delete_heading

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_heading"`
| `page_id` | `ObjectId` |
| `template_heading_title` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"heading_deleted"` |
| `page_id` | `ObjectId` |
| `heading_title` | `string` |

## delete_alias

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_alias"` |
| `alias_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"alias_deleted"` |
| `alias_id` | `ObjectId` |

# Action: Move

## move_segment

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"move_segment"` |
| `segment_id` | `ObjectId` |
| `to_parent_id` | `ObjectId` |
| `to_index` | `int` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"segment_moved"` |
| `segment_id` | `ObjectId` |
| `to_parent_id` | `ObjectId` |
| `to_index` | `int` |

## move_template_heading

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"move_template_heading"` |
| `segment_id` | `ObjectId` |
| `template_heading_title` | `str` |
| `to_index` | `int` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"template_heading_moved"` |
| `segment_id` | `ObjectId` |
| `template_heading_title` | `str` |
| `to_index` | `int` |

## move_page

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"move_page"` |
| `page_id` | `ObjectId` |
| `to_parent_id` | `ObjectId` |
| `to_index` | `int` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"page_moved"` |
| `page_id` | `ObjectId` |
| `to_parent_id` | `ObjectId` |
| `to_index` | `int` |

## move_heading

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"move_heading"` |
| `page_id` | `ObjectId` |
| `heading_title` | `str` |
| `to_index` | `int` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"heading_moved"` |
| `page_id` | `ObjectId` |
| `heading_title` | `str` |
| `to_index` | `int` |