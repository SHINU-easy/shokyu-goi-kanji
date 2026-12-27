# 日本語の語彙・文法・常用漢字（日语词汇、语法与常用汉字）

Japanese Vocabulary, Grammar and Joyo Kanji (for Chinese and English speakers)

**ページ：https://shinu-easy.github.io/shokyu-goi-kanji/**

JLPT（日本語能力試験）のN5・N4・N3の目安の語3,479語と、N5・N4の文法182項目に、中国語訳・英語訳とふりがな付きの例文を付けました。常用漢字2,136字には、音訓・画数・簡体字・ピンイン・英語の意味があります。日本語を学ぶ中国語話者・英語話者の生徒と、その授業をする先生のための検索ページです。

面向汉语、英语使用者的日语学习网页：收录JLPT N5、N4、N3参考词汇3,479个和N5、N4语法182项（附中文、英文释义和注音例句），以及常用汉字2,136个（附音训读、笔画数、简体字、拼音和英文释义）。

A searchable list for learners of Japanese who read Chinese or English: 3,479 words (JLPT N5–N3, unofficial levels) and 182 grammar points (N5–N4) with Chinese and English meanings and example sentences with furigana, plus the 2,136 joyo kanji with readings and meanings.

## できること

- 語彙と文法を、日本語・ひらがな・中国語・英語で検索する
- 訳の言葉を選ぶ（中国語と英語・中国語だけ・英語だけ）
- 漢字を、漢字・読み・簡体字・ピンイン（声調なしでも可）・英語で検索する
- 級の目安で絞り込む（語彙はN5・N4・N3・追加、文法はN5・N4、漢字はN5〜N1・なし）
- 日本語と中国語で意味が違う語・字だけを出し、違いの説明を読む（説明は日本語）
- 例文のふりがなを出す・消す。訳や漢字の読みをかくして、覚えたか確かめる
- 語の中の漢字からその字へ、漢字の語の例からその語へ移る
- 端末の音声で、語の読みを聞く
- 選んだ条件の語・漢字を印刷する：一覧、または書き込み式のテスト（中国語を書く・英語を書く・日本語を書く・読みを書く・漢字を書く）。数（20・50・100・全部）、ばらばらの順、例文、赤字の解答を選べます

## 級について

**級は公式のものではありません。** JLPTは級ごとの語彙・漢字・文法のリストを公開していないので、学習の目安として使ってください。一覧によって級が違う語には、その旨を書いています。

- 「追加」の15語は、よく使うので足した語です（「看護師」「ごめんなさい」など）。
- 文法の級は、Wikibooks「[JLPT Guide](https://en.wikibooks.org/wiki/JLPT_Guide)」（文法項目の一覧は Jonathan Waller の作成と書かれています）を参考に決めました。全項目の照合はできていません。同じ資料がN5に置く「～すぎる」「～なくちゃいけない」は、ここではN4に置いています。
- N3の語は、出典のリストから、表記だけが違う語をまとめ、単独で使いにくい字や重なる語など37語を外した2,080語です。
- 漢字の「なし」165字は、級の出典のリストにない常用漢字です（多くは2010年の改定で加わった字）。
- 「分・無・身・可・里・坊・孝」の7字は出典のリストにないため、語彙の級をもとに独自に級を付けました。

## 出典

- 語・漢字と級：Jonathan Waller「[JLPT Resources](https://www.tanos.co.uk/jlpt/)」（[Creative Commons BY](https://www.tanos.co.uk/jlpt/sharing/)）。表記の一部を改め、重なる語をまとめ、漢字は常用漢字だけを取り出しました。データは [jamsinclair/open-anki-jlpt-decks](https://github.com/jamsinclair/open-anki-jlpt-decks) と [Bluskyo/JLPT_Vocabulary](https://github.com/Bluskyo/JLPT_Vocabulary)（どちらもMIT License。[LICENSE-MIT-data.txt](LICENSE-MIT-data.txt)）を使いました。
- 漢字の字種・音訓：「常用漢字表」（平成22年内閣告示第2号）
- 画数・簡体字・ピンイン：上野振宇作成の日中漢字データ。Unicode Unihan Database（[LICENSE-Unicode.txt](LICENSE-Unicode.txt)）、《通用规范汉字表》（2013年）、OpenCC（[LICENSE-OpenCC-Apache-2.0.txt](LICENSE-OpenCC-Apache-2.0.txt)・[NOTICE-OpenCC.txt](NOTICE-OpenCC.txt)）などをもとにしています。ピンインは、ふだん使う読みにしぼりました。
- 中国語訳・英語訳（漢字の英語の意味も）・例文・文法の説明・日中の違いの説明：上野振宇が Claude と共同で作成した独自のもの。例文のふりがなは、自動で付けたあと全文を点検しました。中国語訳と英語訳は、母語話者の確認をまだ受けていません。

## 表記

日本語の文の中で中国語を示すときは “　” で囲み、日本語の語は「　」で囲んでいます（例：“汽车”は日本語の「自動車」）。

## ファイル

- `index.html`：ページ本体
- `words.json`：語彙のデータ（1行1語）。`l` 級、`w` 語、`r` 読み、`z` 中国語訳、`en` 英語訳、`e` 例文（`{漢字|ふりがな}`）、`n` 日中の違い、`d` 一覧によって級が違う語
- `grammar.json`：文法のデータ（1行1項目）。`l` 級、`c` 分類、`t` 文型、`s` つなぎ方、`z` 中国語の意味、`en` 英語の意味、`d` 説明、`e` 例文（文・中国語訳・英語訳）、`n` 注意
- `kanji.json`：漢字のデータ（1行1字）。`l` 級、`k` 字、`o` 音、`u` 訓、`en` 英語の意味、`s` 画数、`h` 簡体字、`p` ピンイン、`n` 日中の違い、`b` 級を独自に付けた字

## 利用条件

学校教育・ご自身の学習には自由にお使いください。商用で利用する場合は、上野振宇へご一報ください。第三者のデータは、それぞれのライセンスに従ってください。

© 上野振宇（Shin'u UENO）
