# Starting Giude
---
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

![image](https://user-images.githubusercontent.com/65584699/235419118-0edc358c-84ac-4cb0-b0bd-f89f6e1a8c66.png)

---
# Board   
In Board collection, there are categories which were set by us like `AI친구`, `강아지` etc.   
```Example: Board > AI친구 > post```   

___`post`___   
About posts in each categories.
|field|function|
|---|---|
|`content` (string)|post's content|
|`email` (string)|writer's email|
|`favName` (string)|name of the category|
|`name` (string)|user's name|
|`time` (string)|writing time|
|`title` (string)|post's title|

---
# ChatRoomList
___`ChatRoomList`___

Chatting with Users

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


---
# fav
About categories and the user who belong.   
___`fav`___
|field|function|
|---|---|
|`favName` (string)|name of category|
|`users` (array)|list of users who belong the category|


---
# user
User's information

___`user`___

|field|function|
|---|---|
|`notification` (collection)|notifications|
|`email` (string)|the user's email|
|`frineds` (array)|user's friends list|
|`request` (array)|requests of being friend|

___`notification`___
|field|function|
|---|---|
|`content` (string)|content of notification|
|`time` (string)|announce time|
|`type` (string)|notification's type, system or request|
---