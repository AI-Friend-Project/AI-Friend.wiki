# Giude

# Ai Chat
___`AIChat`___

Each user has an AI Chat document.
|field|function|
|---|---|
|`check` (array)|related to read processing (1 : read, 2 : not read)|
|`key` (string)|The name of the current document|
|`lastChat` (string)|last chat sent|
|`name` (array)| The names of the interlocutors|
|`time` (timeStamp)| The last time the chat was sent|
|`uid` (array)| the uid of the interlocutors|
|`Chats` (collection)|Conversations|

___`Chats`___

Map one chat to one document.
|field|function|
|---|---|
|`message` (string)|Chat content|
|`name` (string)|Sender name  |
|`time` (timeStamp)|The last time the chat was sent |
|`uid` (string)| sender's uid|

![image](https://user-images.githubusercontent.com/65584699/235417520-f836c61a-437a-409f-8db7-8f6510e75f7b.png)
