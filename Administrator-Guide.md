## RapidPro Integration

To notify ChatPro when a new chat message has been received, add the following webhook to your group chat flow:

 * URL: _/api/v1/message/new/_
 * Method: _POST_
 * Query parameters:
     * contact: the UUID of the contact that received the message
     * text: the text of the message
     * group: the UUID of the contact group that the message was routed to
     * token: your organization's ChatPro secret token
 
For example:

```
http://chat.rapidpro.io/api/v1/message/new/?contact=@contact.uuid&text=@step.value&group=bef530c4-5d84-4c1e-ad82-7a563866446c&token=1234567890
```

To notify ChatPro when a new chat contact has been registered, add the following webhook to your registration flow:

 * URL: _/api/v1/contact/new/_
 * Method: _POST_
 * Query parameters:
     * contact: the UUID of the contact that received the message
     * group: the UUID of the contact group that contact has joined
     * token: your organization's ChatPro secret token
 
For example:

```
http://chat.rapidpro.io/api/v1/contact/new/?contact=@contact.uuid&group=bef530c4-5d84-4c1e-ad82-7a563866446c&token=1234567890
```

To notify ChatPro when a contact has left group chat

 * URL: _/api/v1/contact/del/_
 * Method: _POST_
 * Query parameters:
     * contact: the UUID of the contact that received the message
     * token: your organization's ChatPro secret token
 
For example:

```
http://chat.rapidpro.io/api/v1/message/new/?contact=@contact.uuid&token=1234567890
```