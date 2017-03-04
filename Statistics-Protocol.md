# Table of Contents

* [Get](#action-get) — Get statistics

# Reference

| Action | Description |
|--------|-------------|
| [`get_story_statistics`](#get_story_statistics) | Get statistics for a story. |
| [`get_story_statistics_hierarchical`](#get_story_statistics_hierarchical) | Get noncumulative statistics for a story. |
| [`get_section_statistics`](#get_section_statistics) | Get statistics for a section. |
| [`get_paragraph_statistics`](#get_paragraph_statistics) | Get statistics for a paragraph. |
| [`get_page_frequencies`](#get_page_frequencies) | Get page frequencies. |
| [`get_word_synonyms`](#get_word_synonyms) | Get synonyms for a given word. |

# Action: Get

## get_story_statistics

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_story_statistics"` |
| `story_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_story_statistics"` |
| `statistics` | `StatisticsDescription` |

#### StatisticsDescription

| Field | Value | Description |
|-------|-------|-------------|
| `word_frequency` | `dict` | Key: `string` -> Value: `int` |
| `word_count` | `int` |

## get_story_statistics_hierarchical

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_story_statistics_hierarchical"` |
| `story_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_story_statistics_hierarchical"` |
| `hierarchy` | `HierarchyDescription` |

#### HierarchyDescription

| Field | Value | Description |
|-------|-------|-------------|
| `section_id` | `ObjectId` |
| `preceding_subsections` | `list[HierarchyDescription]` |
| `inner_subsections` | `list[HierarchyDescription]` |
| `succeeding_subsections` | `list[HierarchyDescription]` |
| `statistics` | `StatisticsDescription` |

##### StatisticsDescription

| Field | Value | Description |
|-------|-------|-------------|
| `word_frequency` | `dict` | Key: `string` -> Value: `int` |
| `word_count` | `int` |

## get_section_statistics

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_section_statistics"` |
| `section_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_section_statistics"` |
| `statistics` | `StatisticsDescription` |

#### StatisticsDescription

| Field | Value | Description |
|-------|-------|-------------|
| `word_frequency` | `dict` | Key: `string` -> Value: `int` |
| `word_count` | `int` |

## get_paragraph_statistics

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_paragraph_statistics"` |
| `section_id` | `ObjectId` |
| `paragraph_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_paragraph_statistics"` |
| `statistics` | `StatisticsDescription` |

#### StatisticsDescription

| Field | Value | Description |
|-------|-------|-------------|
| `word_frequency` | `dict` | Key: `string` -> Value: `int` |
| `word_count` | `int` |

## get_page_frequencies

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_page_frequencies"` |
| `story_id` | `ObjectId` |
| `wiki_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_page_frequencies"` |
| `pages` | `list[PageFrequency]` |

#### PageFrequency

| Field | Value | Description |
|-------|-------|-------------|
| `page_id` | `ObjectId` |
| `section_frequencies` | `dict` | Key: `string` (stringified ObjectId) -> Value: `int` |

## get_word_synonyms

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"get_word_synonyms"` |
| `word` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"got_word_synonyms"` |
| `synonyms` | `list[string]` |