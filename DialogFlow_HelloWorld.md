## DialogFlowとは？
言語解析システム。音声認識や言葉のゆらぎ等の複雑な処理を行ってくれる。
## Googleアカウント取得
Googleアカウントがあれば、、DialogFlowコンソールを利用することができる。  
https://dialogflow.com/  

## 初級編　: 会話文が静的なケース
### Agent作成
AgentボタンからAgentを作成して初期設定する。  
**「CREATE」ボタンを押すこと！**
``` 
Agent name:好きな名前を英語で
DEFAULT LANGUAGE:ja
``` 
![Agent作成](https://github.com/ppm-clw/h2b-dev-wiki/blob/master/img/df_agent.png)

### Intents作成
「Create Intenｔs」ボタンから、「User says」、「Text Response」に、質問文、返答文を記入する。 
* 入力内容
``` 
User says：「こんにちわ。」  
Text Response：「こんにちわ。今日の天気は晴れです。」  
```
「Save」ボタンから作成を完了する。  

### 動作確認
「Try it now」からチャット質問をして、返答を確認する。  
```
U:こんにちわ。
D:こんにちわ。今日の天気は晴れです。
```
## 中級編 : 言語ゆらぎを補正する
Entityから言語ゆらぎを定義して学習した回答をさせます。    
まず以下の会話をしたいとします。  
```
U:今日の東京の天気は？
D:東京の天気は、晴れです。
```
以下の会話の場合も、「東京」の天気の結果を出したいため、同じIntentを利用したい場合があります。
```
U:今日のサウス周辺の天気は？
D:サウスの天気は、晴れです。
```
この場合、Entityを使い、用語を定義してマッピングすることができます。  
右上のEntityボタンから、
![Entity作成](https://github.com/ppm-clw/h2b-dev-wiki/blob/master/img/df_entity.png)
例えば、以下のように指定することで、「reference value」=「synonym」として認識する。  
```
Entity　name : Region
Enter reference value : 東京
Enter synonym : 東京、東京都、サウス、サウスタワー
```
Intentに戻り、UseSayの単語「東京」をダブルクリックして、「@Region」を指定する。（色がかわる）
![Entityの指定](https://github.com/ppm-clw/h2b-dev-wiki/blob/master/img/df_usesay_entity.png)

Text responseに、以下を指定することで、回答も動的することができる。
```
今日の $Region.original の天気は晴れです。
```

```
U:今日のサウス周辺の天気は？
D:サウスの天気は、晴れです。
```

## 上級編 : 外部のデータを取得して会話を少し動的
FullFillment（WebFook）を利用して、外部サーバから値を取得して動的に会話をさせる。  

* サンプルコード：楽天APIで商品ランキングを言わせる  
https://github.com/ppm-clw/ecmall-item-search-api-sample  

* 会話シナリオ  
```
U:楽天の商品ランキング1位はなんですか？　　
D:現在の楽天商品ランキング1位は、「モンスターハンター：ワールド（通常版） カプコン」です。　　
```

![Fullfilment作成](https://github.com/ppm-clw/h2b-dev-wiki/blob/master/img/df_fullfilment2.png)

Flaskを起動後にngrokを起動して、URLを指定して、”Save”する。  



