# KoGPT
- Key model for chatbots that generate answers to users' chats

## Baseline & Dataset
Baseline code : [Korean Language Model for Wellness Conversation](https://github.com/nawnoes/WellnessConversation-LanguageModel)

Dataset : [주제별 텍스트 일상 대화 데이터](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=543)

## Process
- Data Preparation
- Data Preprocessing
- Using pretrained weight
- Train the model
- Validate the model

## How to make AIFriend?
### 1. Data Preparation
- Download the `dataset`

- This project used only `Kakao` data in the `source data compression(원천데이터 압축파일)` in the Training/Validation folder in dataset.   
If you proceed in the same environment as the project, you only need to use `Kakao` data.
- If necessary, you can proceed with the learning by using additional refining.

![image](https://user-images.githubusercontent.com/106819072/236674042-d85fd090-4702-418a-b140-80f642c48b6f.png)   
`(Project folder)/data/kakao` - Place the prepared `KAKAO.txt` files (Collect all the txt files in the `/data/kakao/`)
***
### 2. Data Preprocessing
- In `(Project folder)/preprocess/split_new.py` code, Check the `path` that exists at the top, set it correctly, and run it.   
It preprocesses data, Kogpt2 can be fine-tuned to AIFriend.

- At this time, `exceptions` are processed so that `certain words` such as `politics/ideologies` are not learned for a document, but you can also modify the project file directly to make better exceptions.
***
### 3. Using pretrained weight
- Use the `Word2Vec pretrained model` for extracting interest categories[(download link)](https://drive.google.com/file/d/1IFR9lOlI6cGEh5qvHXpZUZiEjxYNaNFd/view?usp=share_link)   
![image](https://user-images.githubusercontent.com/106819072/236671690-f13a4997-c54c-4f89-aeb2-6ff403d07b05.png)   
Place the files to `(Project folder)/core/AIfriend/Keybert/`

- Use the `kogpt2 pre-trained model` provided by SKT (provided by `transformers` library)

- The `pretrained weight of the AIfriend` that we used in the project[(download link)](https://drive.google.com/file/d/18QUTlPGYHU2YTluTbt-XOoWI034HGHv-/view?usp=share_link)   
(Please note that the `model weight` may have learned the `bias or incorrect knowledge` of the data)
***
### 4. Train the model
- In `(Project folder)/train/run_auto_regressive.py` code, Check the `path` that exists at the top, set it correctly, and run it.   
Automatically load the `skt pre-trained kogpt2 model` and training with preprocessed data.

- `Hyperparameters` such as `learning rate` and `epoch` can be adjusted as you want.
***
### 5. Validate the model
- You can test directly on the code before testing on the server and client.

- In `(Project folder)/example/kogpt2-text-generation.py` code, AIfriend can be tested using `trained kogpt2` before it is used on the server.

# Server with Firestore(DB)
- Connect between the server and the client by `network socket` and using `thread` to make multiple connections
- Manage `conversations with chatbots` and `expansion of interests channel`, the one of the core of the AIfriend project
## Demo.py

## functions.py