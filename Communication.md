### How it works

* When something to share is posted to a Newebe from the client, it sends an HTTP request to each contact of the newebe.
* Every time an action that requires sharing is done, an activity is created.
* If an error occurs while sharing, request is not resend. The error data are stored inside activity.
* When an request is received, a corresponding activity is created. This kind of activity does not 
store error.
* Newebe owner can claim for synchronization. When it occurs, it asks to each contact to resend all its data from last month.
* Via UI, the user can claim for a "sending retry" when an error is logged inside an activity.

### Request format

Communications are based on REST principles. It uses HTTP protocol to carry data from one Newebe to one another. All data sent are written in JSON. Objects are sent one by one, each object have a field that tells which type of document it is and one field that contains author key (contact key).

### Contact client

To facilitate contact communication programming a contact client is available. 