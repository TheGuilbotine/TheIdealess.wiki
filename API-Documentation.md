# API-Routes

**Goal**: _Choose a couple of API Routes to implement._

To make a REST API request you may combine a URL with an HTTP method `GET`, `POST`, `PUT`, or `DELETE`. Logged in users may only `POST`, `PUT`, `DELETE` owned Lists and Tasks, which are dynamically rendered AJAX requests. Any verification will be validated with session authentication.

| Resources |
| -------- |
| 1. [Lists](https://github.com/TheGuilbotine/TheIdealess/wiki/API-Documentation#lists) |
| 2. [Tasks](https://github.com/TheGuilbotine/TheIdealess/wiki/API-Documentation#tasks) |
| 3. [Tags](https://github.com/TheGuilbotine/TheIdealess/wiki/API-Documentation#tags) |
| 4. [Users](https://github.com/TheGuilbotine/TheIdealess/wiki/API-Documentation#users) |

## Lists
A logged in user can `GET` any Lists available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/lists` | `GET` | request all list collections |
| `/api/:username/lists` | `GET` | request all list collections owned by a specific user|
| `/api/list/:id` | `GET` | request a single list by the id number |

A logged in user can `POST`, `PUT`, or `DELETE` only Lists owned by the same user:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/lists` | `POST` | create a new list |
| `/api/list/:id` | `PUT` | edit the list with the id |
| `/api/list/:id` | `DELETE` | delete the list with the id |

## Tasks
A logged in user can `GET` any Lists available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/tasks` | `GET` | request all task collections |
| `/api/list/:id/tasks` | `GET` | request all tasks in a list |
| `/api/:username/tasks` | `GET` | request all task collections owned by a specific user|
| `/api/tasks/:tag` | `GET` | request all tasks |

A logged in user can `POST`, `PUT`, or `DELETE` only Lists owned by the same user:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/list/:id/tasks` | `POST` | create a new task belonging to a list |
| `/api/task/:id` | `PUT` | edit the task by the id |
| `/api/task/:id` | `DELETE` | delete the list with the id |

## Tags
A logged in user can `GET` any Lists available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/tags` | `GET` | request all tag collections |
| `/api/list/:id/tags` | `GET` | request all tags in a list |
| `/api/:username/tags` | `GET` | request all tag collections labeled by a specific user|
| `/api/tag/:id/lists` | `GET` | request all lists by a tag id |

A logged in user can `POST`, `PUT`, or `DELETE` only Lists owned by the same user:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/tags` | `POST` | create a new tag |
| `/api/list/:id/tags` | `POST` | create a new tag belonging to a list |
| `/api/tag/:id` | `PUT` | edit the tag by the id |
| `/api/tag/:id` | `DELETE` | delete the tag by the id |

## Users
A logged in user can `GET` any Lists available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/users` | `GET` | request all user collections |
| `/api/user/:id/lists` | `GET` | request all lists owned by a user |
| `/api/user/:id` | `GET` | request a specific user|

A logged in user can not `POST`, `PUT`, or `DELETE`.