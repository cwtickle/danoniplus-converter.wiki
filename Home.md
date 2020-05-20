# Dancing☆Onigiri Chart Converter

## ツール本体
- [https://cwtickle.github.io/danoniplus-converter/index.html](https://cwtickle.github.io/danoniplus-converter/index.html)

## 使い方
1. 譜面ファイル(dos.txtなど)を上記ページにドロップして  
変換ファイル(dos_js.txt)をダウンロードします。
2. HTMLファイルを上記ページにドロップして変換ファイル(danoni.html)をダウンロードします。
3. ダウンロードした2ファイルを、[Dancing☆Onigiri (CW Edition)](https://cwtickle.github.io/danoniplus/releases/)のフォルダ群の中の  
[danoni]フォルダ（[danoni]フォルダと同一階層であれば、他のフォルダでも可）に移動して  
`danoni.html`をダブルクリックして起動できれば初期コンバート完了です。 

## コンバート後の手順 
4. 音源ファイルをDancing☆Onigiri (CW Edition)のフォルダ群の中の[music]フォルダに入れます。
5. htmlファイルをテキストエディタで開き、以下の譜面ヘッダーを見直してください。
```
|adjustment=0| -> 譜面位置にズレがあれば、数値を変更してください。単位はフレーム数です。(1秒＝60フレーム)
|titlesize=| -> 曲タイトルがはみ出ている場合、数値を入れてください。
|musicUrl=nosound.mp3| -> 実際の音源ファイル名に変更します。
```

