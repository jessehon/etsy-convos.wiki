## List Threads

### Request:
```json
GET /threads/
GET /threads/?folder=inbox
GET /threads/?folder=outbox
```

Retrieves a list of threads visible to the current user that is not deleted. Records are in descending order using latest message date.
Specifying a folder will further filter results to either the inbox or the outbox (sent). As long as there is a single message inside the thread that is received by the user (deleted or not), it will appear in their inbox. Vice-versa for the outbox/sent folder.

### Response (200 OK) :

| Field         | Type        | Description   |
| ------------- | ------------| ------------- |
| id            | Int         | Unique id of the message |
| subject       | Char        | Subject of the messages in the thread |
| last_message  | Message     | Object containing a preview of the message |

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
        "id": 1,
        "subject": "Hello world",
        "last_message": {
            "id": 4,
            "sender": 2,
            "recipient": 1,
            "body_excerpt": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
            "is_read": false
        }
    },
    {
        "id": 1,
        "subject": "Another hello world",
        "last_message": {
            "id": 7,
            "sender": 1,
            "recipient": 3,
            "body_excerpt": "Ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
            "is_read": false
        }
    }
]
```

___
### Request:
```json
GET /threads/:thread_id/
```

Retrieves the thread that matches the `thread_id` parameter as well as the latest message that is not deleted.

### Response (200 OK):

| Field         | Type        | Description   |
| ------------- | ------------| ------------- |
| id            | Int         | Unique id of the message |
| subject       | Char        | Subject of the messages in the thread |
| last_message  | Message     | Object containing a preview of the message |

| Field         | Type        | Description   |
| ------------- | ------------| ------------- |
| id            | Int         | Unique id of the message |
| sender        | Int         | Unique id of the user that sent this message |
| recipient     | Int         | Unique id of the user that received this message |
| body_excerpt  | Char        | First 50 characters of the 'body' with trailing "..." if necessary |
| is_read       | Bool        | Boolean of whether the message is read  |

### Example:
```json
{
    "id": 1,
    "subject": "Hello world",
    "last_message": {
        "id": 4,
        "sender": 2,
        "recipient": 1,
        "body_excerpt": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam euismod, ante a tincidunt suscipit, ex arcu malesuada nunc",
        "is_read": false
    }
}
```
