# KeyBERT

# Word2Vec
We use this W2V model to calculate similarity between keywords from user's chat and categories.
And it returns _max_ctg_ that has the largest similarity above 0.8.
## Starting Guide
Install konlpy and soynlp

```
pip3 install konlpy
pip3 install soynlp
```

Get _keyword_mmr_ to use.
```python
def key_bert(user_id, database, model_ST, model_W2V, category):
...
    keyword_mmr = mmr(doc_embedding, candidate_embeddings, candidates, top_n=5, diversity=0.7)
```

## How to work
> First. Cut the keywords that get from Keybert into spaces.

> Second. Check the words are in the trained model.

> Third. ``max_score = 0.79999`` Set the minimum score that considered similarity between the word and the category. The higher score has more similarity.

> Fourth. Calculate similarity using Word2Vec.

> Finally. It returns the one word that has the highest similarity of user's keywords.

## Dataset
[주제별 텍스트 일상 대화 데이터](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=543)

# Adding Category