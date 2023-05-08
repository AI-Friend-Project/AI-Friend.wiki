# Server with Firestore(DB)
- Connect between the server and the client by `network socket` and using `thread` to make multiple connections
- Manage `conversations with chatbots` and `expansion of interests channel`, the one of the core of the AIfriend project
## Demo.py
### Load various pre-trained models
```python
#model loading
root_path = '../..'   
...   
model_W2V = word2vec.Word2Vec.load('./Keybert/model_W2V')
```
- Load the pretrained model that contains `KoGPT2`, `Word2Vec`, `Tokenizer`, `SentenceTransformer`.
- Please write the correct path

***
### Modify the category
```python
# Adding category in here.
category = ['여행', '음악', '게임', '동물', '옷', '음식', '운동', '독서', '요리']
```
- Modify the category that you want.   
If you change the category, you should make a new `fav`, `Board` [(Reference)](https://github.com/AI-Friend-Project/AI-Friend/wiki/Firebase#board)

***
### Main loop
```python
try:
    while True:
        print('>> Waiting for a new connection')
        client_socket, addr = server_socket.accept()  
        user_sockets.append(client_socket)
        print("Current user : ", len(user_sockets))
        start_new_thread(threaded, (client_socket, addr))
except ...
finally ...
```
- Generate a thread by receiving user information from the network socket

***
### Thread server
```python
def threaded(client_socket, addr):
```
- When a new user accesses the server, it is managed through a new thread.
```python
...
data = client_socket.recv(2048)
...
original_data = data.decode('utf-8')
...
if original_data[:6] == 'AIchat':
                    uid = original_data[6:]
                    KoGPT(uid, db, model, tokenizer, push_service, model_ST, model_W2V, category)
...
```
- The client sends a prefix `AIchat` to have a conversation with chatbot.   
Additionally, receive a `uid` to access firestore.
***

## functions.py
### Main function(KoGPT)
- Called by network socket prefix `AIchat`, Create AIfriend answers and make judgments about adding interests.
```python
def KoGPT(...):
...
# Document search
    document_name = db.collection(u'AIChat').where('uid', 'array_contains', uid).get()[0].id
    AIchat_ref = db.collection(u'AIChat').document(document_name).collection('Chats')
```
- Chatting log document is loaded by Document search

```python
def KoGPT(...):
...
    tokenized_indexs = tokenizer.encode(user_chat_list[0])
    input_ids = torch.tensor([tokenizer.bos_token_id, ] + tokenized_indexs + [tokenizer.eos_token_id]).unsqueeze(0)
    sample_output = model.generate(input_ids=input_ids)
    answer = tokenizer.decode(sample_output[0].tolist()[len(tokenized_indexs) + 1:], skip_special_tokens=True)
```
- Use `tokenizer` and `trained KoGPT2` to generate answers to user chat


```python
def KoGPT(...):
...
    # In each 'fav_max_count', server starts extracting interests
    if keybert_check != -1:
        keybert_check = keybert_check % fav_max_count
    if keybert_check == 0:
        # Category connecting each 'fav_max_count' user chatting
        category_connect(uid, db, model_ST, model_W2V, category)
```
- In each 'fav_max_count', call `category_connect(...)` to connect the user and interest `board`

***
### Main function(category_connect)
```python
def category_connect(...):
    bert_keyword = key_bert(uid, db, model_ST, model_W2V, category)
```
- Call `key_bert(...)` to get keyword in user chatting.

```python
def category_connect(...):
...
    if bert_keyword in category:
        email = db.collection(u'user').where('uid', '==', uid).get()[0].id
        check = db.collection("fav").document(bert_keyword).get().to_dict()['users']
...
            db.collection("fav").document(bert_keyword).update({"users": firestore.ArrayUnion([email])})
            AIchat_ref.add({'message': bert_keyword + '에 관심있구나! 내가 비슷한 취향을 가진 친구들을 소개시켜줄게! 내 관심사 탭에 가볼래?', 'time': firestore.SERVER_TIMESTAMP, 'uid': 'AIfriend'})
```
- If a user's interest `keyword` is in a `category`, then add the user to the interest `board`.

***
### Sub functions
```python
def getToken(...):
```
- Function used to acquire `token` of client.
```python
def sendMessage(...):
```
- Use the `token` of the client to raise the push alarm.
```python
def chatting_delay(...):
```
- Delay function to make AIfriend feel like a person
```python
def key_bert(...):
```
- Checking the [reference](https://github.com/AI-Friend-Project/AI-Friend/wiki/Recommend#how-to-work).