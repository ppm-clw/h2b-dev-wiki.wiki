# Mac便利アプリ
### Chromeアドオン
https://chrome.google.com/webstore/detail/restlet-client-rest-api-t/aejoelaoggembcahagimdiliamlcdmfm　　

### iTerm2
* 基本的な設定  
https://qiita.com/ruwatana/items/8d9c174250061721ad11
* 詳細の設定値　  
https://uittie.com/blog/2014/02/24/20140224iterm2%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9%E3%81%BE%E3%81%A8%E3%82%81%E3%81%A6%E3%81%BF%E3%81%9F/
* sshのkeepalive設定  
https://qiita.com/ruwatana/items/8d9c174250061721ad11  
https://rcmdnk.com/blog/2014/08/23/computer-linux-putty/
  
### MacVim
https://github.com/splhack/macvim-kaoriya
### Alfred
https://www.alfredapp.com/

# Mac設定もろもろ
### フォルダパスのMac←→Win変換
* Mac→Win　　
```
#!/bin/bash
# クリップボードに格納されたパスをmacからwinへ置換して再びクリップボードへ格納するスクリプト
pbpaste | sed -E 's/\/Volumes\/CAP_SHARE\//M:\\/' | sed -E 's/\//\\/g' | tr -d '\n' | pbcopy
```
* Win→Mac　　
```
#!/bin/bash
# クリップボードに格納されたパスをwinからmacへ置換して再びクリップボードへ格納するスクリプト
pbpaste | sed -E 's/M:\\/\/Volumes\/CAP_SHARE\//'| sed -E 's/\\/\//g' | tr -d '\n' | pbcopy
```
### Macショートカットなど
https://qiita.com/y-temp4/items/76ce0867987953601cff
### bashrcをターミナル起動時に読み込ませる
http://takuya-1st.hatenablog.jp/entry/20110102/1293970212
http://nassyi.hateblo.jp/entry/2014/09/18/001122
### ディスプレイを開いたら起動しないようにする
* 電源ボタンを押さないと起動しないようにする
```sudo nvram AutoBoot=%00```
* ディスプレイが開いたら起動するようにする
```sudo nvram AutoBoot=%03```