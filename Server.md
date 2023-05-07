# Server

# KoGPT
- key model for chatbots that generate answers to users' chats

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
Download the `dataset`

This project used only `Kakao` data in the `source data compression(원천데이터 압축파일)` in the Training/Validation folder in dataset.

If you proceed in the same environment as the project, you only need to use `Kakao` data.

If necessary, you can proceed with the learning by using additional refining.

![image](https://user-images.githubusercontent.com/106819072/236670473-f535c012-8525-48ba-8be2-395b11778ada.png)

`(Project folder)/data/kakao` - Place the prepared `KAKAO.txt` files (Collect all the txt files in the `/data/kakao/`)
***
### 2. Data Preprocessing
In `(Project folder)/preprocess/split_new.py` code, Check the `path` that exists at the top, set it correctly, and run it.

It preprocesses data, Kogpt2 can be fine-tuned to AIFriend usage.

At this time, `exceptions` are processed so that `certain words` such as `politics/ideologies` are not learned for a document, but you can also modify the project file directly to make better exceptions.
***
### 3. Using pretrained weight
Use the `Word2Vec pretrained model` for extracting interest categories[(download link)]
