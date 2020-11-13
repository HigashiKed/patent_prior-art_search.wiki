## 実験結果メモ

- TFiDF_normal.prel  
キーワード抽出:TFiDF/英語以外の言語も含んでいる/全部orで繋いだクエリ/descriptionだけ  
```
            _body = {
                "query": {
                    "multi_match": {
                        "fields": ["description.p"],
                        "query": words_query 
                    }
                }
            }
```