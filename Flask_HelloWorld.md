
## FlaskでHelloWorld
* ソースフォルダの作成
```
cd
mkdir flask
cd flask
```
* hello.py
``` 
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    name = "Hello World"
    return name

@app.route('/good')
def good():
    name = "Good"
    return name

if __name__ == "__main__":
    app.run(debug=True)
```

## サーバ起動＆動作確認
```
# python hello.py
```
ブラウザから以下にアクセスして、「Hello World」と表示されれば成功。
http://localhost:5000/

