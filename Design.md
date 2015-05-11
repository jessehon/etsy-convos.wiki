## Design assumptions

* Users will only be able to reply to the last message on the thread, whether or not the message was one that was sent or received - i.e. a single flat thread per conversation.
* Assuming the read state behaves similar to email and is on a per message basis.
* Although not specifically mentioned, assuming there is an ability to delete a particular message, which is similar to email.
* Assume read and delete are mutually exclusive, similar to email where a message can be deleted yet still marked as unread

## Design considerations

* Reading the full 'body' on thread with a list of convos could potentially be very slow as the content could potentially be 64k characters. One way to solve this, together with pagination is to truncate and take an excerpt of the message and only show the full content when requested.
* Given that RESTFul APIs are stateless and GET requests should be a read-only request, viewing the message would not automatically toggle the 'is_read' state. Instead a separate POST request is required to set the 'read' state.
* In order for a new convo on an old thread to be visible, the display order of the threads must change and display the thread with the most recent message first.
* There are multiple ways of structuring and implementing this backend. I have gone into more detail of some of the implementations below.

Note: * designate the need for an index.

![](https://raw.githubusercontent.com/jessehon/etsy-convos/master/docs/images/design-1.png)

**Selected design**

The image above shows 2 tables, convo_threads and convo_messages. With every convo_thread there should always be at least one related convo_message.

Even though the subject relates to the message, it remaining consistent with every message. Having to repeat this 'subject' for every single record becomes costly in terms of storage as the number of messages grow - therefore it made sense storing it with the 'convo_threads', especially since it will already require joining into that table to group the messages together. The downside is when accessing individual messages, even not wanting to see related messages, will require joining onto the 'convo_threads' table. As requirements change however, this speed to storage tradeoff may no longer be best.

As there is only a single sender and single recipient, instead of going for a separate table and joining the data in, the sender and recipient information can be compacted into the same table as separate fields. Though this is faster without the join, it does add some complex with checks in every query to see if the user is a sender or a recipient before being able to read the 'is_read' or 'deleted_at' fields. 

Besides the obvious primary keys and foreign keys requiring an index, I have also included them in the 'deleted_at' fields as these are very commonly used throughout to determine whether a message can be shown to the user. The downside of sharing this record for both sender and recipient means we won't be able to remove the record without affecting the other party, hence the 'deleted_at' field.

Storing the derived 'last_message_at' field on the thread is to assist with sorting the threads by descending order.
This is to save time from having each thread scan to look at its related messages to find the most recent record and then use that to sort. Although the 'last_message' is already fetched in some views, it is slightly different. 'last_message' depends on the user, whilst the other 'last_message_at' only saves the timestamp of the most recent overall.

![](https://raw.githubusercontent.com/jessehon/etsy-convos/master/docs/images/design-2.png)

Similar to the previous design, this variant separates out the user related information as a separate table as described above, potentially allowing for any number of senders or recipients allowing the application to support multiple recipients. Handling deletes could be made simpler as well by simply deleting the ConvoMessageUser record would delete the message for a user. The message will however need a full list of participants stored for other users to access, most likely with the ConvoThread. 

![](https://raw.githubusercontent.com/jessehon/etsy-convos/master/docs/images/design-3.png)

Looking at Etsy's actual implementation of the convo feature, it seems slightly different to the brief and assignment requirements. The actual implementation seems to only store the overall state of the thread, whether or not the entire thread with respect to the user has any unread messages and whether it has been deleted. When a new message arrives, these status' seem to be just reset, restoring the entire previously deleted thread for example. In that case, the illustrated design may make the most sense as we no longer require the read/unread or deleted status on the message level.

![](https://raw.githubusercontent.com/jessehon/etsy-convos/master/docs/images/design-4.png)

Finally, all the information can be stored as a single table, where the first record of a thread would have parent_id of null, and the subject. Subsequent records would link back to their parent record and have a subject of null. This allows for multithreaded messages (multiple branches). This linked-list behaviour and will require us to scan messages to be able to build the list. This also presents a problem for pagination as we will need to first calculate the tree for the entire record set in order to not potentially miss messages from a thread and build a paginated list of threads. Adding a reference to the root thread node would also help improve the speed of building this tree. However, if the user just wanted to see a flat list of messages with no threads and only wanted to see the previous replies when clicking into it, then this could potentially be a good solution.

## Design decision

Ultimately selected the design-1 due to it's simplicity and my assumptions given the assignment requirements.

## Pagination

