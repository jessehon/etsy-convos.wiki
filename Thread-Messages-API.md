## Create Thread Message Reply

### Request:
```json
POST /api/threads/:thread_id/messages/
```

Creates a message in the existing thread of 'thread_id' with the sender as the current user and the recipient as the other user in the thread.

| Field         | Type            | Description   |
| ------------- | ----------------| ------------- |
| body          | Char            | Body content of the message |

Example:
```json
{
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
}
```

### Response (201 CREATED):

| Field         | Type        | Description   |
| ------------- | ------------| ------------- |
| id            | Int         | Unique id of the message |
| sender        | Int         | Unique id of the user that sent this message |
| recipient     | Int         | Unique id of the user that received this message |
| body          | Char        | Body content of the message |
| is_read       | Bool        | Boolean of whether the message is read  |

### Example:
```json
{
    "id": 3,
    "sender": 2,
    "recipient": 1,
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
    "is_read": false
}
```

___
## List Thread Messages

### Request:
```json
GET /api/threads/:thread_id/messages/
```

Retrieves a list of messages that is part of this thread that is not deleted. Records are in descending order using id. 

### Response (200 OK):

| Field         | Type        | Description   |
| ------------- | ------------| ------------- |
| id            | Int         | Unique id of the message |
| sender        | Int         | Unique id of the user that sent this message |
| recipient     | Int         | Unique id of the user that received this message |
| body_excerpt  | Char        | First 50 characters of the 'body' with trailing "..." if necessary |
| is_read       | Bool        | Boolean of whether the message is read  |

### Example:
```json
[
    {
        "id": 8,
        "sender": 2,
        "recipient": 1,
        "body_excerpt": "Lorem ipsum dolor sit amet, consectetur adipiscin...",
        "is_read": false
    },
    {
        "id": 7,
        "sender": 1,
        "recipient": 3,
        "body_excerpt": "Ipsum dolor sit amet, consectetur adipiscing elit...",
        "is_read": false
    }
]
```