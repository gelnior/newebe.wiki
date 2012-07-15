### How it works

* When something to share is posted to a Newebe from the client, newebe server sends an HTTP request to each contact.
* Every time an action that requires sharing is done, an activity is created.
* If an error occurs while sharing, request is not resend. The error data are stored inside activity.
* When an request is received, a corresponding activity is created. This kind of activity does not 
store error.
* Newebe owner can claim for synchronization. When it occurs, it asks to each contact to resend all its data from last month.
* Via UI, the user can claim for a "sending retry" when an error is logged inside an activity.

### Request format

Communications are based on REST principles. It uses HTTP protocol to carry data from one Newebe to one another. All data sent are written in JSON. Objects are sent one by one, each object have a field that tells which type of document it is and one field that contains author key (contact key).

Example: to share a micropost with a given contact, a newebe sends an HTTP POST request to 

    https://given-contact.domain.com/microposts/contacts/

Request body looks like :

```javascript
{
    "doc_type": "MicroPost",
    "attachments": [ ],
    "author": "Gelnior",
    "authorKey": "zazpeeey034340ôpovbnvbnpnkly3609oplk,p6d",
    "isMine": true,
    "content": "I like to share.",
    "date": "2012-07-14T17:17:39Z"
}
```

### Contact client (for newebe developers)

To facilitate contact communication programming a contact client is available. 

Example :

Send a post to every contacts

```python
from newebe.lib.http_util import ContactClient
from newebe.profile.models import UserManager
from newebe.contacts.models import ContactManager
from newebe.news.models import Micropost

user = UserManager.getUser()
micropost = MicroPost(
    authorKey = user.key,
    author = user.name,
    content = data['content'],
    attachments = []
)

contacts = ContactManager.getTrustedContacts()
client = ContactClient(activity)
for contact in contacts:
    try:
        client.post(contact, path, doc.toJson(localized=False))
    except HTTPError:
        print("error occured")
```