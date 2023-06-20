# Element "Bot"
## Child elements
- [**Replies**]()  
  
The "Bot" element is the main element of your xml document, since all further instructions of your bot are described within it.  
Your xml file should begin with this element.

## Attributes
- ### token  
The **token** is a required attribute of the "Bot" element and must contain the API Token of your bot.

A simple example:
```xml
<Bot token="api_token">
    <Replies>
        ...
    </Replies>
</Bot>
```