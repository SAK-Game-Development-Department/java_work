# java_work

Java Silver(SE 11、SE17対応版)対策学習ノート。

Oracle Certified Java Programmer, Silver SE 11対策として受講した講座教材の内容を、章ごとに1ファイルの構造化ノート(`教材ノート/chN-章題.md`)にまとめた個人的な学習記録である。教材は第三者コンテンツのため、逐語の全コピーではなく、各節の用語定義・規則・一覧を再構成して採録している。

## 構成

| ファイル | 章(TOC番号) | 小節数 | 主な内容 |
| --- | --- | --- | --- |
| 教材ノート/ch2-オブジェクト指向.md | 第2章 オブジェクト指向 | 11 | オブジェクト指向、クラスとインスタンス |
| 教材ノート/ch3-Java基礎.md | 第3章 Java基礎 | 22 | データ型、演算子、制御構文 |
| 教材ノート/ch4-Javaアルゴリズム.md | 第4章 Javaアルゴリズム | 14 | 基礎アルゴリズム |
| 教材ノート/ch5-配列.md | 第5章 配列 | 9 | 配列の宣言と操作 |
| 教材ノート/ch6-クラス定義.md | 第6章 クラス定義 | 19 | 変数、メソッド、コンストラクタ、アクセス制御 |
| 教材ノート/ch7-継承、ポリモフィズム.md | 第7章 継承、ポリモフィズム | 17 | 継承、オーバーライド、抽象クラス、インタフェース |
| 教材ノート/ch8-例外処理.md | 第8章 例外処理 | 13 | try-catch、throws、throw |
| 教材ノート/ch9-ラムダ式.md | 第9章 ラムダ式 | 8 | ネストクラス、匿名クラス、関数型インタフェース、ラムダ式 |
| 教材ノート/ch10-Java 8 のAPI.md | 第10章 Java 8のAPI | 6 | java.time、LocalDate、LocalTime、LocalDateTime |
| 教材ノート/ch11-Java 11 追加内容.md | 第11章 Java 11追加内容 | 5 | 可変長引数、var、クラスパス、モジュール・システム |
| 教材ノート/ch12-Java 17 追加内容.md | 第12章 Java 17追加内容 | 7 | switch式、テキストブロック、パターンマッチング、レコードクラス、シールクラス |

## 使い方

- 見出しは「N-M. 節題」の形式で、Nが章(TOC)番号、Mが小節番号。
- 各章の最終節はまとめ(第11章を除く)。
- 試験前提: Oracle Certified Java Programmer, Silver SE 11(SE17対応版)。
## 問題を解く(310問)

講座の「問題を解く」に収録される確認問題310問を、章別のJSONファイル(`questions/chN-章題.json`)に採録した。出所はserver.bookns.jpのmondais/searchからの読み取り専用取得(2026-12-02)で、baseInfo/allの`mondaiData`と全件数(310/310)を照合済みである。

| ファイル | 章(TOC番号) | 問数 |
| --- | --- | --- |
| questions/ch2-オブジェクト指向.json | 第2章 オブジェクト指向 | 18 |
| questions/ch3-Java基礎.json | 第3章 Java基礎 | 38 |
| questions/ch4-Javaアルゴリズム.json | 第4章 Javaアルゴリズム | 43 |
| questions/ch5-配列.json | 第5章 配列 | 30 |
| questions/ch6-クラス定義.json | 第6章 クラス定義 | 45 |
| questions/ch7-継承、ポリモフィズム.json | 第7章 継承、ポリモフィズム | 68 |
| questions/ch8-例外処理.json | 第8章 例外処理 | 33 |
| questions/ch9-ラムダ式.json | 第9章 ラムダ式 | 9 |
| questions/ch10-Java 8 のAPI.json | 第10章 Java 8のAPI | 6 |
| questions/ch11-Java 11 追加内容.json | 第11章 Java 11追加内容 | 5 |
| questions/ch12-Java 17 追加内容.json | 第12章 Java 17追加内容 | 15 |

各ファイルは当該章の問題を`subsectionId`順、同一小節内は`mondaiId`順に並べる。問題文(mondaiText)・選択肢・正解(seikai)・解説(kaisetsu)はAPI応答の原文のまま採録し、選択肢(sentakushi)のみJSON文字列から配列へ構造化した。問題形式は`mondaiType`欄(1=単一選択、2=複数選択、4=並べ替え)で区別する。
