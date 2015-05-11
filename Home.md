Please refer to the following:

* [Design](https://github.com/jessehon/etsy-convos/wiki/Design)

With django rest framework, you are able to communicate with a number of different formats but by default json and api. Pass in the GET param format=json to view the responses as json.

* [Messages API](https://github.com/jessehon/etsy-convos/wiki/Messages-API)
* [Threads API](https://github.com/jessehon/etsy-convos/wiki/Threads-API)
* [Thread-Messages API](https://github.com/jessehon/etsy-convos/wiki/Thread-Messages-API)

Todo:
* Fix weird sorting issue that is breaking a test
* Deploy and host application to heroku
* Add unread count and message count to threads API
* Implement POST /api/threads/read
* Implement POST /api/threads/unread
* Implement DELETE /api/threads/
* Implement GET /api/threads/?folders=trashed
* Clean up and refactor perform_create message triggers into signals
* Clean up horrible Django ORM workaround to do SELECT EXISTS without reverting to plain SQL
* Remove unused dependencies/template code
* Add indexes to deleted_at timestamp fields
* Add ability to restore deleted messages
* Add validation to prevent sending message to yourself
* Implement pagination, caching
* Add more tests to cover model/query methods