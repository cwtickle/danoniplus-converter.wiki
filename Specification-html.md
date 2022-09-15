# htmlファイル変換仕様

## 前提条件
- ファイル中に `<h`と`>`が含まれていれば、htmlファイルと見做します。

## 変換仕様
- 基本的にはファイル中の文字列検索を行い、HTML5用の固定文言に置き換えます。

### 1. `<embed>`, `<object>`タグ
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

### 2. `<head>`タグ（開始タグ）
- `<head>`タグ（開始タグ）があれば、`<meta>`タグがあるかどうかを検索します。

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

### 3. `<head>`タグはあるが`<meta>`タグが無い場合
- `<meta>`タグを挿入します。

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

### 4. `</head>`タグ（閉じタグ）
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


### 5. `<head>`タグが無い場合
- `<head>`タグが無い場合は、`<meta>`, `<title>`, `<script>`を挿入します。

#### 変換後
```html
<head>
    <meta charset="utf-8">
    <title>Dancing Onigiri</title>
    <script src="../js/danoni_main.js" charset="UTF-8"></script>
</head>
```

