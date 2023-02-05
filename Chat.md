The Guilded API documentation for the following functions can be found here: https://www.guilded.gg/docs/api/chat

## CreateMessage
Call it by providing a channel ID string and an encoded message object as parameters.

Message object:
| Field | Type | Description | Default |
|---|---|---|---|
| content | string | Message content string. | |
| embeds | table | Table of an embed object. The chat embed model can be found [here](https://www.guilded.gg/docs/api/chat/ChatEmbed). | |
| isPrivate | boolean | Whether to only show the message to mentioned users or not. | `false` |
| isSilent | boolean | Whether to ping the replied-to user or not. | `false` |
| replyMessageIds | table | Table containing the string of message IDs you want to reply to. | |

```lua
CreateMessage(channelID, json.encode({content = "Hello World!", isSilent = true}))
```

The request will return error code `400` if the parameters are incorrect.

## UpdateMessage
Call it by providing a channel ID, a message ID, and an encoded message object as parameters.

Message object:
| Field | Type | Description |
|---|---|---|
| content | string | Message content string. |
| embeds | table | Table of an embed object. The chat embed model can be found [here](https://www.guilded.gg/docs/api/chat/ChatEmbed). |

```lua
UpdateMessage(channelID, messageID, json.encode({content = "Updated message!"}))
```

The request will return error code `400` if the parameters are incorrect.