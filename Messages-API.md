## Request:
```json
GET /messages/:message_id
```

Retrieves the message that matches the `message_id` parameter

## Response:

| Field         | Type        | Description   |
| ------------- | ------------| ------------- |
| id            | Int (R)     | Unique id of the message |
| thread        | Int (R)     | Unique id of the thread that this message belongs to |
| sender        | Int (R)     | Unique id of the user that sent this message |
| recipient     | Int (R)     | Unique id of the user that received this message |
| subject       | Char (R)    | Subject of the thread/message - will be the same for every message in the thread |
| body          | Char (R)    | Body content of the message |
| read_at       | Char (R)    | Timestamp of when the current accessing user has first read the message  |
| deleted_at    | Char (R)    | Timestamp of when the current accessing user has deleted the message  |

## Example:
```json
{
    "id": 3,
    "thread": 1,
    "sender": 2,
    "recipient": 1,
    "subject": "Hello world",
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
    "read_at": null,
    "deleted_at": null
}
```

## Request:
```json
DELETE /messages/:message_id
```

Soft deletes the message that matches the `message_id` parameter, setting the `deleted_at` to current timestamp

## Response:

| Field         | Type        | Description   |
| ------------- | ------------| ------------- |
| id            | Int (R)     | Unique id of the message |
| thread        | Int (R)     | Unique id of the thread that this message belongs to |
| sender        | Int (R)     | Unique id of the user that sent this message |
| recipient     | Int (R)     | Unique id of the user that received this message |
| subject       | Char (R)    | Subject of the thread/message - will be the same for every message in the thread |
| body          | Char (R)    | Body content of the message |
| read_at       | Char (R)    | Timestamp of when the current accessing user has first read the message |
| deleted_at    | Char (R)    | Timestamp of when the current accessing user has deleted the message |

## Example:
```json
{
    "id": 3,
    "thread": 1,
    "sender": 2,
    "recipient": 1,
    "subject": "Hello world",
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
    "read_at": null,
    "deleted_at": "2015-05-09T10:24:15Z"
}
```

## Request:
```json
POST /messages/:message_id/read
POST /messages/:message_id/unread
```

Marks the current message as read or unread, setting the `read_at` to current timestamp or null.

## Response:

| Field         | Type        | Description   |
| ------------- | ------------| ------------- |
| id            | Int (R)     | Unique id of the message |
| sender        | Int (R)     | Unique id of the user that sent this message |
| recipient     | Int (R)     | Unique id of the user that received this message |
| subject       | Char (R)    | Subject of the thread/message - will be the same for every message in the thread |
| body          | Char (R)    | Body content of the message |
| read_at       | Char (R)    | Timestamp of when the current accessing user has first read the message  |
| deleted_at    | Char (R)    | Timestamp of when the current accessing user has deleted the message  |

## Example:
```json
{
    "id": 3,
    "thread": 1,
    "sender": 2,
    "recipient": 1,
    "subject": "Hello world",
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
    "read_at": "2015-05-08T10:24:15Z",
    "deleted_at": null
}
```
