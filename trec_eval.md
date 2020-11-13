## trec_evalの使い方
### ファイル構成
```
└── trec_eval
    ├── Dockerfile
    ├── ans.qrel
    ├── clef.qrel
    ├── docker-compose.yml
    └── pred.prel
```
### 実行方法  
1. dockerを起動  
2. docker-composeが起動しているか確認  
`docker-compose ps`  
3. trec_eval内で以下のコマンド実行実行  
`docker-compose run --rm app trec_eval -q ans.qrel pred.prel -m recall`  

