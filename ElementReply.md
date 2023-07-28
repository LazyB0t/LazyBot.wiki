# Element "Reply"

The "Reply" element is for storing a specific reply to a user's message, but it can also be used to control the order in which replies are sent and to set up validation of incoming data.

For example:  
A user has sent a "/start" message to the bot. We decided that this user's request would cause a registration process during which we would query his personal data in turn to register him in our system, and then decide to save those data in our database. It is with the "Reply" element and the "wait" attribute that we can set this up with ease.  
So we can actually build whole entire individual processes, not just a "user request -> reply" system.
## Attributes
- ### wait
The **"after"** attribute is **required** and its value determines the request from the user, after which the list of responses specified within this element should be sent.  
A **"request"** is an incoming text message from the user or the [**returned value of the button**]() the user clicked.  
Min length of the attribute value is **1**; max length of the attribute value is **4096**.

## Valid values
- [**Element Reply**]()  
  min number = 1; max number = unlimited

## Example:
```xml
<Replies after="/start">
    <Reply>
        ...
    </Reply>
    <Reply wait="text">
        ...
    </Reply>
  ...
</Replies>
```