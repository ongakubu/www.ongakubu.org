# HPの編集方法（演奏会ページの追加）

このリポジトリの**main**ブランチが https://www.ongakubu.org/ に公開されている  
**main**にコミットすると数分で反映される  
プルリクエストは無効化されているので直接mainにコミットする  
編集には書き込み権限のあるGitHubアカウントでのログインが必要  

### 手順1：新しいページを作成する

1. リポジトリのトップでブランチが **main** になっていることを確認
2. **Add file → Create new file**
3. ファイル名に `joint-concert-2027/index.html` のように「フォルダ名/index.html」と入力（フォルダは自動で作成される。フォルダ名は半角英数字とハイフンのみ。URLは `https://www.ongakubu.org/フォルダ名/` になる）
4. 本文に下の「ページテンプレート」を貼り付けて、【　】の部分とコメントの部分を書き換える
5. **Commit changes** で main へ直接コミット

### 手順2：トップページにリンクを記載する

1. **index.html** を開き、鉛筆アイコン（Edit this file）をクリック
2. `Concert` のブロック（既存の演奏会の3行）を探し、その下に下の「トップページ用スニペット」を貼り付けて書き換える
3. **Commit changes** で保存

### 手順3：公開確認

- 数分待って `https://www.ongakubu.org/フォルダ名/` を開く
- トップページからリンクを辿れるか確認する
- 反映されていないときは、もう数分待つ／キャッシュを消す（Ctrl+Shift+R）

### 画像（チラシなど）を入れたいとき

1. ページのフォルダ（index.htmlがあるフォルダ）を開く → **Add file → Upload files** で、「image」フォルダに入れた画像をフォルダごとドラッグ＆ドロップしてコミットする
2. ページの中では `<img src="image/ファイル名.jpg" style="width:100%;max-width:600px;">` と書くと表示される（デスクトップで大きくなりすぎないよう、表示幅は最大600pxに制限している）
3. 画像は事前にサイズを落としておく（目安：横1200px以下、数百KB程度）

### チラシのPDFを載せたいとき

PDFはそのまま埋め込むとスマホで表示が崩れることがあるため、画像に変換して載せる

1. PDFをJPGまたはPNGに変換する（無料の変換サイトを使うか、PDFを開いてスクリーンショットを撮る。画質を保ちたい場合は変換サイトの方が画質を保てる）
2. 変換した画像を上の「画像」の手順でアップロードして表示する
3. PDF自体もアップロードして、画像をタップしたらPDFが開く形にすると親切設計である

   `<a href="image/ファイル名.pdf"><img src="image/ファイル名.jpg" style="width:100%;max-width:600px;"></a>`

   タップできることが分かるよう、画像の下に「タップでチラシPDFを開く」と一言添えておくとよい

### 注意点

- 見た目は共通の `/css/style.css` で決まっているため、テンプレートのクラス名（`paper`、`linetitle`、`bodytext`）をそのまま使うと他のページと揃えられる
- 文章と画像の原本は、手元にも保存しておくこと
- 間違えてもコミット履歴から元に戻せる

### ページテンプレート

```html
<!doctype html>
<html>
<head>
	<title>【演奏会名】 | Gakushuin Music Society</title>
	<meta name="description" content="【演奏会名】 Gakushuin Music Society, since 1922. All rights reserved.">
	<link rel="icon" href="/image/favicon.ico">
	<meta charset="utf-8" />
	<meta name="viewport" content="width=device-width, initial-scale=1" />
	<link rel="stylesheet" href="/css/style.css">
</head>
<body>
	<nav class="global-navbar">
		<div class="global-navbar-logo"><a href="/">学習院輔仁会音楽部</a></div>
		<ul class="global-navlinks">
			<input type="checkbox" id="checkbox_toggle" />
			<label for="checkbox_toggle" class="global-navbar-hamburger">&#9776;</label>
			<div class="global-navbar-menu">
				<li><a href="/#Concert">Concert</a></li>
				<li><a href="/#News">News</a></li>
				<li><a href="/support/">Support</a></li>
				<li><a href="/contact/">Contact</a></li>
			</div>
		</ul>
	</nav>
	<div class="paper">
		<h2 class="linetitle">【演奏会名】</h2>
		<!-- チラシ画像がある場合は次の2行のファイル名を書き換えてください。ない場合は下2行を消してください -->
		<p class="bodytext" style="text-align:center;"><a href="image/ファイル名.pdf"><img src="image/ファイル名.jpg" style="width:100%;max-width:600px;"></a></p>
		<p class="bodytext" style="text-align:center;">タップでチラシPDFを開く</p>
		<table>
			<tr><th class="left">日付</th><td class="left">【2027年◯月◯日（◯）】</td></tr>
			<tr><th class="left">時間</th><td class="left">【◯:◯◯開場、◯:◯◯開演】</td></tr>
			<tr><th class="left">会場</th><td class="left">【会場名】</td></tr>
			<tr><th class="left">チケット</th><td class="left">【無料／有料、予約方法など】</td></tr>
			<tr><th class="left">お問い合わせ</th><td class="left"><a href="/contact/">お問い合わせフォーム</a>より</td></tr>
		</table>
	</div>
	<div class="paper">
		<h2 class="linetitle">曲目</h2>
		<h3 class="linetitle">【団体名】</h3>
		<p class="bodytext">【曲名】<br>作詞：【　】／作曲：【　】<br>指揮：【　】／伴奏：【　】</p>
		<h3 class="linetitle">【団体名】</h3>
		<p class="bodytext">【曲名】<br>作詞：【　】／作曲：【　】<br>指揮：【　】／伴奏：【　】</p>
	</div>
	<footer class="copyright">Copyright&nbsp;&copy;&nbsp;<span id="year"></span>&nbsp;Gakushuin&nbsp;Music&nbsp;Society</footer>
	<script type="text/javascript" src="/js/script.js"></script>
</body>
</html>
```

### トップページ用スニペット

```html
		<h3 class="linetitle">【演奏会名】</h3>
		<p class="bodytext">日付：【20〇〇年◯月◯日（◯）】<br>時間：開場◯:◯◯、開演◯:◯◯<br>会場：【会場名】</p>
		<p class="bodytext"><a href="/フォルダ名/">詳細をみる</a></p>
```
