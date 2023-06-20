# Element "Replies"

The "Replies" element is an important part of your bot's structure; it is through it that you define a list of replies to a specific outgoing request from a user.

## Attributes
- ### after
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
  ...
</Replies>
```