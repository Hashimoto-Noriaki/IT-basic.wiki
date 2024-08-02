<h1>データベースを速くするためのチューニングについて</h1>
<h1>チューニングとは</h1>
<p>いい感じになるように調整することがチューニングですが、
ここでいうチューニングとはDBの処理がスムーズになるように調整するイメージです。</p>
<p>⚫︎補足
DBはデータベースの略</p>
<p>#DBが遅い理由
DBの処理が遅い理由は下の２点みたいです。</p>
<p>1.<code>クエリがたくさんある</code>から
2.<code>1本のクエリが遅い</code>から</p>
<p>1点ずつみていきます。</p>
<p>⚫︎クエリがたくさんある
・<code>SELECTの大量発行N+1問題</code>のことでループ処理の中でSQLを発行し、SQLが増えすぎてしまうことです。
joinとeager_loadを使うみたいです。下の記事を参照お願いします。</p>
<p><a href="https://qiita.com/Hashimoto-Noriaki/items/00107984dc6fbd929f7f">https://qiita.com/Hashimoto-Noriaki/items/00107984dc6fbd929f7f</a></p>
<p>・<code>INSERTが遅くなるケースです。</code>
大量のINSERTをするケースです。</p>
<p>1.バッチ処理
2.データ移行
　これを<code>バルクINSERT</code>で速くできます。</p>
<p><a href="https://qiita.com/Hashimoto-Noriaki/items/98c62f40d6f3f5482dc4">https://qiita.com/Hashimoto-Noriaki/items/98c62f40d6f3f5482dc4</a></p>
<p>⚫︎1本のクエリが遅い
DBの検索が遅くなる原因としてDBの量が増えるからです。
この解決策は下の流れみたいです。</p>
<p>1.<em><strong>インデックスをはる</strong></em>
2.<em><strong>実行計画の確認</strong></em>
3.<em><strong>パーティションをはる</strong></em></p>
<p>それぞれみていきます。</p>
<p>1.インデックスをはる
インデックスの確認方法
<code>desc テーブル名show create table　テーブル名</code></p>
<p><a href="https://qiita.com/Hashimoto-Noriaki/items/bd078d0fabd4a737a971">https://qiita.com/Hashimoto-Noriaki/items/bd078d0fabd4a737a971</a></p>
<p>2.実行計画の確認</p>
<p><a href="https://qiita.com/Hashimoto-Noriaki/items/789c5bd7441faceb7564">https://qiita.com/Hashimoto-Noriaki/items/789c5bd7441faceb7564</a></p>
<p>3.パーティション</p>
<p><a href="https://qiita.com/Hashimoto-Noriaki/items/6a4dd9c5f0e1d2cf5203">https://qiita.com/Hashimoto-Noriaki/items/6a4dd9c5f0e1d2cf5203</a></p>
<p><em><strong>SELECT</strong></em>、<em><strong>INSERT</strong></em>の大量発行が多いみたいです</p>
<p>⚫︎補足</p>
<p><code>クエリ</code>とは<em><strong>データベース管理システムの命令文</strong></em>のこと</p>
<p>⚫︎参考資料</p>
<p><a href="https://wa3.i-3-i.info/word12921.html">https://wa3.i-3-i.info/word12921.html</a></p>
<p>⚫︎参考動画</p>
<p><a href="https://m.youtube.com/watch?v=UWSWKUMd71Q&amp;list=PL-1KBX2gDRujQaRgEByueezHBiqHP8KDD&amp;index=13">https://m.youtube.com/watch?v=UWSWKUMd71Q&amp;list=PL-1KBX2gDRujQaRgEByueezHBiqHP8KDD&amp;index=13</a></p>
<h1>SQLとは</h1>
<p>SQLとは<em><strong>データベース言語</strong></em>と言ってプログラミング言語ではありません。
<em><strong>データベースを操作するための言語</strong></em>です。
言い換えるとSQLを使いデータベースに命令を出す言語です。
このSQLからの命令を受け取るのは<code>DBMS(データベース管理システム)</code>
と呼ばれるプログラムです。
字の通りDBを管理するものです。
※ DB（データベースの略称) これからはDBと略します。
これがSQLによりファイルを消したり書き換えたりされます。</p>
<h1>SQLの基本ルール</h1>
<p>SQLの書き方のルールを説明していきます。</p>
<p>①<em><strong>文の途中に改行を入れ、行の先頭や途中に半角のスペースが入れられる</strong></em></p>
<p>②<em><strong>SQLのコメントアウトの方法</strong></em>
コメントアウトの方法は以下の２つです。
1 <em><strong>-- ハイフン2つ</strong></em>
2  /<em>から</em>/までがコメントになる</p>
<pre><code class="language-sql">/* 野球部の３年生のデータ*/

SElECT 体重, 身長 --体のデータのみ
FROM 3年生

</code></pre>
<p>③<em><strong>予約語について</strong></em>
SELECTやWHEREなどの命令にう使う単語は***予約語(keyword)***と言って
<em><strong>大文字と小文字の区別がありません。</strong></em></p>
<p>ex)
SELECT * from 3年生　　　　　
sELect * FroM 3年生</p>
<p>でもデータを取得できたりします。
ただこれだとわかりづらいので大文字や小文字を揃えたりします。</p>
<h1>リテラルについて</h1>
<p>'のようなシングルクオテーションはデータの種類そのものを表します。
数値や文字列など表記どおりの値の総称です。390、&quot;PHP&quot;、2021-12-27といった数値や文字列、
日付がリテラルにあたります。</p>
<p>⚫︎<em><strong>リテラルの記述のルール</strong></em>
・<code>'が使われていない記述は数値として扱われる。</code>
・<code>'が使われている記述は数値文字列として扱われる。</code>
・<code>'が使われていて'2021-12-27'のような記述は日付として扱われる。</code></p>
<p>ex)
1000は数字として扱われるが、'1000'は文字としての扱い。</p>
<pre><code class="language-sql">INSERT INTO 3年生
VALUES ('2021-12-27','ピッチャー',70) --日付は日付として扱い。ピッチャーは文字列。70は数字

</code></pre>
<h1>データ型</h1>
<p>もし数値が下のように文字列としてDBに入れたら大変です。</p>
<pre><code class="language-sql">VAlUES ('７0','1８0')

</code></pre>
<p>この数値が　身長や体重のデータだったら尚更大変ですよね？
そこで<code>数値が文字列としてデータの中に入らないための機能がDBにはあります。</code>
DBには複数のテーブルがあり、行と列から成り立っています。
列には名前があり、列ごとに格納できるデータの種類を表す<em><strong>データ型</strong></em>を定めています。</p>
<p>⚫︎データ型の種類</p>

データ | 区分 | データ型の種類
-- | -- | --
数値 | 整数値 | INTEGER型
数値 | 少数 | DEMICAL型,REAL型
文字列 | 固定長 | CHAR型
文字列 | 可変長 | VARCHAR型
日付と時刻 |   | DATETIME型,DATE型,TIME型


<blockquote>
<p>引用　スッキリわかるSQL入門より</p>
</blockquote>
<p>特にINTEGER型、CHAR型、VARCHAR型は多くのDBMS製品で利用されているみたいです。</p>
<p>⚫︎補足
DBMSとは
<a href="https://it-trend.jp/database/article/89-0070">https://it-trend.jp/database/article/89-0070</a></p>
<p>●<code>データ型の特徴</code>
・テーブルの各列にはデータ型が指定
・列には、データ型の種類の情報しか入らない
・DBMS製品によって利用できるデータ型が異なる</p>
<p>⚫︎<code>VARCHAR型(可変長)とCHAR型(固定長)の違い</code>
・VARCHAR型(可変長)は氏名や本やプロジェクト名などのデータの桁数が変動するもの
・CHAR型(固定長)は社員番号やID、郵便番号などのデータの桁数が決まっているもの</p>
<p>⚫︎補足
<a href="https://legoliss.co.jp/%E3%80%90sql%E3%80%91%E7%B5%B1%E4%B8%80%E3%83%AB%E3%83%BC%E3%83%AB%E3%82%92%E4%BD%9C%E3%82%8D%E3%81%86%EF%BC%81%E3%81%8A%E3%81%99%E3%81%99%E3%82%81sql%E8%A8%98%E8%BF%B0%E3%83%AB%E3%83%BC%E3%83%AB/"><a href="https://legoliss.co.jp/%E3%80%90sql%E3%80%91%E7%B5%B1%E4%B8%80%E3%83%AB%E3%83%BC%E3%83%AB%E3%82%92%E4%BD%9C%E3%82%8D%E3%81%86%EF%BC%81%E3%81%8A%E3%81%99%E3%81%99%E3%82%81sql%E8%A8%98%E8%BF%B0%E3%83%AB%E3%83%BC%E3%83%AB/">https://legoliss.co.jp/【sql】統一ルールを作ろう！おすすめsql記述ルール/</a></a></p>
<p>⚫︎参考資料
<a href="https://www.amazon.co.jp/%E3%82%B9%E3%83%83%E3%82%AD%E3%83%AA%E3%82%8F%E3%81%8B%E3%82%8BSQL%E5%85%A5%E9%96%80-%E7%AC%AC2%E7%89%88-%E3%83%89%E3%83%AA%E3%83%AB222%E5%95%8F%E4%BB%98%E3%81%8D-%E3%82%B9%E3%83%83%E3%82%AD%E3%83%AA%E3%82%B7%E3%83%AA%E3%83%BC%E3%82%BA-%E4%B8%AD%E5%B1%B1%E6%B8%85%E5%96%AC/dp/4295005096"><a href="https://www.amazon.co.jp/%E3%82%B9%E3%83%83%E3%82%AD%E3%83%AA%E3%82%8F%E3%81%8B%E3%82%8BSQL%E5%85%A5%E9%96%80-%E7%AC%AC2%E7%89%88-%E3%83%89%E3%83%AA%E3%83%AB222%E5%95%8F%E4%BB%98%E3%81%8D-%E3%82%B9%E3%83%83%E3%82%AD%E3%83%AA%E3%82%B7%E3%83%AA%E3%83%BC%E3%82%BA-%E4%B8%AD%E5%B1%B1%E6%B8%85%E5%96%AC/dp/4295005096">https://www.amazon.co.jp/スッキリわかるSQL入門-第2版-ドリル222問付き-スッキリシリーズ-中山清喬/dp/4295005096</a></a></p>
<p><a href="https://qiita.com/chida09/items/d4b33a28b918958f267f">https://qiita.com/chida09/items/d4b33a28b918958f267f</a></p>
<p><a href="https://rfs.jp/sb/sql/s02/01-20.html#:~:text=%E3%81%A8%E4%BA%88%E7%B4%84%E8%AA%9E-,%E3%83%AA%E3%83%86%E3%83%A9%E3%83%AB%EF%BC%88literal%EF%BC%89,%E5%88%97%E3%80%81%E6%97%A5%E4%BB%98%E3%81%8C%E3%83%AA%E3%83%86%E3%83%A9%E3%83%AB%E3%81%AB%E3%81%82%E3%81%9F%E3%82%8A%E3%81%BE%E3%81%99%E3%80%82"><a href="https://rfs.jp/sb/sql/s02/01-20.html#:~:text=%E3%81%A8%E4%BA%88%E7%B4%84%E8%AA%9E-,%E3%83%AA%E3%83%86%E3%83%A9%E3%83%AB%EF%BC%88literal%EF%BC%89,%E5%88%97%E3%80%81%E6%97%A5%E4%BB%98%E3%81%8C%E3%83%AA%E3%83%86%E3%83%A9%E3%83%AB%E3%81%AB%E3%81%82%E3%81%9F%E3%82%8A%E3%81%BE%E3%81%99%E3%80%82">https://rfs.jp/sb/sql/s02/01-20.html#:~:text=と予約語-,リテラル（literal）,列、日付がリテラルにあたります。</a></a></p>
<!-- notionvc: fae6d10c-7caf-4abc-9dcc-0b791af0212e --># データベースを速くするためのチューニングについて

# チューニングとは

いい感じになるように調整することがチューニングですが、
ここでいうチューニングとはDBの処理がスムーズになるように調整するイメージです。

⚫︎補足
DBはデータベースの略

#DBが遅い理由
DBの処理が遅い理由は下の２点みたいです。

1.`クエリがたくさんある`から
2.`1本のクエリが遅い`から

1点ずつみていきます。

⚫︎クエリがたくさんある
・`SELECTの大量発行N+1問題`のことでループ処理の中でSQLを発行し、SQLが増えすぎてしまうことです。
joinとeager_loadを使うみたいです。下の記事を参照お願いします。

https://qiita.com/Hashimoto-Noriaki/items/00107984dc6fbd929f7f

・`INSERTが遅くなるケースです。`
大量のINSERTをするケースです。

1.バッチ処理
2.データ移行
　これを`バルクINSERT`で速くできます。

https://qiita.com/Hashimoto-Noriaki/items/98c62f40d6f3f5482dc4

⚫︎1本のクエリが遅い
DBの検索が遅くなる原因としてDBの量が増えるからです。
この解決策は下の流れみたいです。

1.***インデックスをはる***
2.***実行計画の確認***
3.***パーティションをはる***

それぞれみていきます。

1.インデックスをはる
インデックスの確認方法
`desc テーブル名show create table　テーブル名`

https://qiita.com/Hashimoto-Noriaki/items/bd078d0fabd4a737a971

2.実行計画の確認

https://qiita.com/Hashimoto-Noriaki/items/789c5bd7441faceb7564

3.パーティション

https://qiita.com/Hashimoto-Noriaki/items/6a4dd9c5f0e1d2cf5203

***SELECT***、***INSERT***の大量発行が多いみたいです

⚫︎補足

`クエリ`とは***データベース管理システムの命令文***のこと

⚫︎参考資料

https://wa3.i-3-i.info/word12921.html

⚫︎参考動画

https://m.youtube.com/watch?v=UWSWKUMd71Q&list=PL-1KBX2gDRujQaRgEByueezHBiqHP8KDD&index=13

# SQLとは

SQLとは***データベース言語***と言ってプログラミング言語ではありません。
***データベースを操作するための言語***です。
言い換えるとSQLを使いデータベースに命令を出す言語です。
このSQLからの命令を受け取るのは`DBMS(データベース管理システム)`
と呼ばれるプログラムです。
字の通りDBを管理するものです。
※ DB（データベースの略称) これからはDBと略します。
これがSQLによりファイルを消したり書き換えたりされます。

# SQLの基本ルール

SQLの書き方のルールを説明していきます。

①***文の途中に改行を入れ、行の先頭や途中に半角のスペースが入れられる***

②***SQLのコメントアウトの方法***
コメントアウトの方法は以下の２つです。
1 ***-- ハイフン2つ***
2  /*から*/までがコメントになる

```sql
/* 野球部の３年生のデータ*/

SElECT 体重, 身長 --体のデータのみ
FROM 3年生

```

③***予約語について***
SELECTやWHEREなどの命令にう使う単語は***予約語(keyword)***と言って
***大文字と小文字の区別がありません。***

ex)
SELECT * from 3年生　　　　　
sELect * FroM 3年生

でもデータを取得できたりします。
ただこれだとわかりづらいので大文字や小文字を揃えたりします。

# リテラルについて

'のようなシングルクオテーションはデータの種類そのものを表します。
数値や文字列など表記どおりの値の総称です。390、"PHP"、2021-12-27といった数値や文字列、
日付がリテラルにあたります。

⚫︎***リテラルの記述のルール***
・`'が使われていない記述は数値として扱われる。`
・`'が使われている記述は数値文字列として扱われる。`
・`'が使われていて'2021-12-27'のような記述は日付として扱われる。`

ex)
1000は数字として扱われるが、'1000'は文字としての扱い。

```sql
INSERT INTO 3年生
VALUES ('2021-12-27','ピッチャー',70) --日付は日付として扱い。ピッチャーは文字列。70は数字

```

# データ型

もし数値が下のように文字列としてDBに入れたら大変です。

```sql
VAlUES ('７0','1８0')

```

この数値が　身長や体重のデータだったら尚更大変ですよね？
そこで`数値が文字列としてデータの中に入らないための機能がDBにはあります。`
DBには複数のテーブルがあり、行と列から成り立っています。
列には名前があり、列ごとに格納できるデータの種類を表す***データ型***を定めています。

⚫︎データ型の種類

| データ | 区分 | データ型の種類 |
| --- | --- | --- |
| 数値 | 整数値 | INTEGER型 |
| 数値 | 少数 | DEMICAL型,REAL型 |
| 文字列 | 固定長 | CHAR型 |
| 文字列 | 可変長 | VARCHAR型 |
| 日付と時刻 |  | DATETIME型,DATE型,TIME型 |

> 引用　スッキリわかるSQL入門より
> 

特にINTEGER型、CHAR型、VARCHAR型は多くのDBMS製品で利用されているみたいです。

⚫︎補足
DBMSとは
https://it-trend.jp/database/article/89-0070

●`データ型の特徴`
・テーブルの各列にはデータ型が指定
・列には、データ型の種類の情報しか入らない
・DBMS製品によって利用できるデータ型が異なる

⚫︎`VARCHAR型(可変長)とCHAR型(固定長)の違い`
・VARCHAR型(可変長)は氏名や本やプロジェクト名などのデータの桁数が変動するもの
・CHAR型(固定長)は社員番号やID、郵便番号などのデータの桁数が決まっているもの

⚫︎補足
[[https://legoliss.co.jp/【sql】統一ルールを作ろう！おすすめsql記述ルール/](https://legoliss.co.jp/%E3%80%90sql%E3%80%91%E7%B5%B1%E4%B8%80%E3%83%AB%E3%83%BC%E3%83%AB%E3%82%92%E4%BD%9C%E3%82%8D%E3%81%86%EF%BC%81%E3%81%8A%E3%81%99%E3%81%99%E3%82%81sql%E8%A8%98%E8%BF%B0%E3%83%AB%E3%83%BC%E3%83%AB/)](https://legoliss.co.jp/%E3%80%90sql%E3%80%91%E7%B5%B1%E4%B8%80%E3%83%AB%E3%83%BC%E3%83%AB%E3%82%92%E4%BD%9C%E3%82%8D%E3%81%86%EF%BC%81%E3%81%8A%E3%81%99%E3%81%99%E3%82%81sql%E8%A8%98%E8%BF%B0%E3%83%AB%E3%83%BC%E3%83%AB/)

⚫︎参考資料
[[https://www.amazon.co.jp/スッキリわかるSQL入門-第2版-ドリル222問付き-スッキリシリーズ-中山清喬/dp/4295005096](https://www.amazon.co.jp/%E3%82%B9%E3%83%83%E3%82%AD%E3%83%AA%E3%82%8F%E3%81%8B%E3%82%8BSQL%E5%85%A5%E9%96%80-%E7%AC%AC2%E7%89%88-%E3%83%89%E3%83%AA%E3%83%AB222%E5%95%8F%E4%BB%98%E3%81%8D-%E3%82%B9%E3%83%83%E3%82%AD%E3%83%AA%E3%82%B7%E3%83%AA%E3%83%BC%E3%82%BA-%E4%B8%AD%E5%B1%B1%E6%B8%85%E5%96%AC/dp/4295005096)](https://www.amazon.co.jp/%E3%82%B9%E3%83%83%E3%82%AD%E3%83%AA%E3%82%8F%E3%81%8B%E3%82%8BSQL%E5%85%A5%E9%96%80-%E7%AC%AC2%E7%89%88-%E3%83%89%E3%83%AA%E3%83%AB222%E5%95%8F%E4%BB%98%E3%81%8D-%E3%82%B9%E3%83%83%E3%82%AD%E3%83%AA%E3%82%B7%E3%83%AA%E3%83%BC%E3%82%BA-%E4%B8%AD%E5%B1%B1%E6%B8%85%E5%96%AC/dp/4295005096)

https://qiita.com/chida09/items/d4b33a28b918958f267f

[[https://rfs.jp/sb/sql/s02/01-20.html#:~:text=と予約語-,リテラル（literal）,列、日付がリテラルにあたります。](https://rfs.jp/sb/sql/s02/01-20.html#:~:text=%E3%81%A8%E4%BA%88%E7%B4%84%E8%AA%9E-,%E3%83%AA%E3%83%86%E3%83%A9%E3%83%AB%EF%BC%88literal%EF%BC%89,%E5%88%97%E3%80%81%E6%97%A5%E4%BB%98%E3%81%8C%E3%83%AA%E3%83%86%E3%83%A9%E3%83%AB%E3%81%AB%E3%81%82%E3%81%9F%E3%82%8A%E3%81%BE%E3%81%99%E3%80%82)](https://rfs.jp/sb/sql/s02/01-20.html#:~:text=%E3%81%A8%E4%BA%88%E7%B4%84%E8%AA%9E-,%E3%83%AA%E3%83%86%E3%83%A9%E3%83%AB%EF%BC%88literal%EF%BC%89,%E5%88%97%E3%80%81%E6%97%A5%E4%BB%98%E3%81%8C%E3%83%AA%E3%83%86%E3%83%A9%E3%83%AB%E3%81%AB%E3%81%82%E3%81%9F%E3%82%8A%E3%81%BE%E3%81%99%E3%80%82)