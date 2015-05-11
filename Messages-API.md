## Create Message

### Request:
```json
POST /api/messages/
```

Creates a new thread with a new message with the sender as the current user.

| Field         | Type            | Description   |
| ------------- | ----------------| ------------- |
| recipient     | Int             | Unique id of the user that received this message |
| subject       | Char            | Subject of the thread/message - will be the same for every message in the thread |
| body          | Char            | Body content of the message |

Example:
```json
{
    "recipient": 1,
    "subject": "Hello world",
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
}
```

### Response (201 CREATED):

| Field         | Type        | Description   |
| ------------- | ------------| ------------- |
| id            | Int         | Unique id of the message |
| thread        | Int         | Unique id of the thread that this message belongs to |
| sender        | Int         | Unique id of the user that sent this message |
| recipient     | Int         | Unique id of the user that received this message |
| subject       | Char        | Subject of the thread/message - will be the same for every message in the thread |
| body          | Char        | Body content of the message |
| is_read       | Bool        | Boolean of whether the message is read  |

### Example:
```json
{
    "id": 3,
    "thread": 1,
    "sender": 2,
    "recipient": 1,
    "subject": "Hello world",
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
    "is_read": false
}
```

## Retrieve Message

### Request:
```json
GET /api/messages/:message_id/
```

Retrieves the message that matches the `message_id` parameter

### Response (200 OK):

| Field         | Type        | Description   |
| ------------- | ------------| ------------- |
| id            | Int         | Unique id of the message |
| thread        | Int         | Unique id of the thread that this message belongs to |
| sender        | Int         | Unique id of the user that sent this message |
| recipient     | Int         | Unique id of the user that received this message |
| subject       | Char        | Subject of the thread/message - will be the same for every message in the thread |
| body          | Char        | Body content of the message |
| is_read       | Bool        | Boolean of whether the message is read  |

### Example:
```json
{
    "id": 3,
    "thread": 1,
    "sender": 2,
    "recipient": 1,
    "subject": "Hello world",
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
    "is_read": false
}
```

___
## Delete Message

### Request:
```json
DELETE /api/messages/:message_id/
```

Soft deletes the message that matches the `message_id` parameter, internally setting the `deleted_at` to current timestamp

### Response (204 NO CONTENT)

___
## Read/Unread Message

### Request:
```json
POST /api/messages/:message_id/read/
POST /api/messages/:message_id/unread/
```

Marks the current message as read or unread, setting the `read_at` to current timestamp or null.

### Response (200 OK):

| Field         | Type        | Description   |
| ------------- | ------------| ------------- |
| id            | Int         | Unique id of the message |
| thread        | Int         | Unique id of the thread that this message belongs to |
| sender        | Int         | Unique id of the user that sent this message |
| recipient     | Int         | Unique id of the user that received this message |
| subject       | Char        | Subject of the thread/message - will be the same for every message in the thread |
| body          | Char        | Body content of the message |
| is_read       | Bool        | Boolean of whether the message is read  |

### Example:
```json
{
    "id": 3,
    "thread": 1,
    "sender": 2,
    "recipient": 1,
    "subject": "Hello world",
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
    "is_read": true
}
```