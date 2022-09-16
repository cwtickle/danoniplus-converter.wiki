# htmlファイル変換仕様

## 前提条件
- ファイル中に `<h`と`>`が含まれていれば、htmlファイルと見做します。

## 変換仕様
- 基本的にはファイル中の文字列検索を行い、HTML5用の固定文言に置き換えます。

### 1. `<pre>`タグの変換ルール
- この処理は他の変換処理に影響するため、最初に処理します。

#### 変換パターン
- 大きく下記4パターンで変換します。  
`<table>`タグ、`<embed>`タグ、`<object>`タグが`<pre>`タグ内に入っていると思うような動作にならないため、該当箇所のみ`<pre>`タグを外す処理を入れています。

|No|変換元パターン|変換後|
|----|----|----|
|1|`<pre>`<br>　`<table ...>`<br>　　`<embed ... />`<br>　`</table>`<br>`</pre>`|`<pre>`<br>`</pre>`<br>(`<center>`)<br>　`<table ...>`<br>　　`<embed ... />`<br>　`</table>`<br>(`</center>`)<br>`<pre>`<br>`</pre>`|
|2|`<pre>`<br>　`<table ...>`<br>　　`<object ... /></object>`<br>　`</table>`<br>`</pre>`|`<pre>`<br>`</pre>`<br>(`<center>`)<br>　`<table ...>`<br>　　`<object ... /></object>`<br>　`</table>`<br>(`</center>`)<br>`<pre>`<br>`</pre>`|
|3|`<pre>`<br>　`<embed ... />`<br>`</pre>`|`<pre>`<br>`</pre>`<br>(`<center>`)<br>　`<embed ... />`<br>(`</center>`)<br>`<pre>`<br>`</pre>`|
|4|`<pre>`<br>　`<object ... /></object>`<br>`</pre>`|`<pre>`<br>`</pre>`<br>(`<center>`)<br>　`<object ... /></object>`<br>(`</center>`)<br>`<pre>`<br>`</pre>`|

### 2. `<embed>`, `<object>`タグ
- 固定文言に置き換えます。valueの部分は初期設定で指定した譜面ファイル名(既定は `dos_js.txt`)が入ります。

#### 変換前
```html
<embed src="tougen_re2.swf" align="baseline" bgcolor="#000000" border="0" width="480" height="475" play="true" loop="true" quality="high">
```

#### 変換後
```html
<input type="hidden" name="externalDos" id="externalDos" value="dos_js.txt">
<div id="canvas-frame"></div>
```

### 3. `<head>`タグ（開始タグ）
- `<head>`タグ（開始タグ）があれば、`<meta>`タグがあるかどうかを検索します。
- 下記3種類の`<meta>`タグを除去したうえで、固有の`<meta>`タグを挿入します。

#### 変換前
```html
<head>
    <meta http-equiv="Content-Type" content="text/html;charset=shift_jis">
    <meta http-equiv="Content-Script-Type" content="text/javascript">
    <meta http-equiv="Content-Style-Type" content="text/css">
```

#### 変換後
```html
<head>
    <meta charset="utf-8">
```

### 4. `<head>`タグはあるが 3.で該当する`<meta>`タグが無い場合
- **charset=utf-8**を指定する`<meta>`タグを挿入します。

#### 変換前
```html
<head>
    <title>...</title>
```

#### 変換後
```html
<head>
    <meta charset="utf-8">
    <title>...</title>
```

### 5. `</head>`タグ（閉じタグ）
- `<head>`タグ（閉じタグ）があれば、その前にCW Edition用のjsファイル読込を挿入します。

#### 変換前
```html
</head>
```

#### 変換後
```html
    <script src="../js/danoni_main.js" charset="UTF-8"></script>
</head>
```


### 6. `<head>`タグが無い場合
- `<head>`タグが無い場合は、`<meta>`, `<title>`, `<script>`を挿入します。

#### 変換後
```html
<head>
    <meta charset="utf-8">
    <title>Dancing Onigiri</title>
    <script src="../js/danoni_main.js" charset="UTF-8"></script>
</head>
```

