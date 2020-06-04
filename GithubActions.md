## 各Actionについて
### code-gen
`openapi.yaml` もしくは `openapi-generator` に修正が入った場合にモデルの自動生成を行います  
サブモジュールとして取り込んでいる `openapi-generator-cli.jar` を使用しています

### mock-json-gen
[mock-server](https://github.com/taroshun32/mock-server) 用のjsonファイルを自動生成します  
[openapi_mock_json_generater](https://github.com/taroshun32/openapi_mock_json_generater) で生成した `openapi-mock-json-generater.jar` を使用しています
