# KeyBERT

# Word2Vec
We use this W2V model to calculate similarity between keywords from user's chat and categories.
And it returns _max_ctg_ that has the largest similarity above 0.8.
## Guide
Install konlpy and soynlp

```
pip3 install konlpy
pip3 install soynlp
```

```python
def key_bert(user_id, database, model_ST, model_W2V, category)
```

## Dataset
[주제별 텍스트 일상 대화 데이터](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=543)

# Adding Category