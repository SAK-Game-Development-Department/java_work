# 第10章 Java 8のAPI(TOC 10-1〜10-6、本文では第9章)

## 10-1. この章のポイント
章の学習項目: Java 8で新しく追加されたAPI。APIとはApplication Programming Interfaceの略で、Javaのプログラミングで便利なクラスやメソッドがまとまっているもの。この章では日付や時刻を扱うAPI(java.timeパッケージ、LocalDateクラス、LocalTimeクラス、LocalDateTimeクラス)を学ぶ。

## 10-2. java.timeパッケージ
- java.timeパッケージはJDK 8で追加された、日付や時刻を扱うAPIがまとめられたパッケージ。
- 従来は`java.util.Calendar`クラスなどで日付や時刻を扱っていたが、Calendarクラスでは日時の足し算などの処理がしづらかったり、マルチスレッド環境でスレッドセーフでなかったりする問題があった。そこでJDK 8で新たに追加された。
- 主なクラス: `LocalDate`(ISO-8601暦体系のタイムゾーンのない日付、例: 2007-12-03)、`LocalTime`(同、タイムゾーンのない時間、例: 10:15:30)、`LocalDateTime`(同、タイムゾーンのない日付/時間、例: 2007-12-03T10:15:30)、`Period`(ISO-8601暦体系における日付ベースの時間の量、例: 「2年3か月と4日」)、`Duration`(時間ベースの時間の量、例: 「34.5秒」)。
- 日付と時刻の解析を行う `DateTimeFormatter` クラスは`java.time.format`パッケージ所属なので注意。

## 10-3. LocalTimeクラス
- JDK 8で追加された時間を扱うクラス。ISO-8601暦体系のタイムゾーンのない時間(例: 12:10:20)を扱う。時刻を表す不変オブジェクトで、ナノ秒の精度まで表される。
- 主なメソッド: `format`(指定フォーマッタで書式設定)、`from`(時間的オブジェクトからインスタンス取得)、`now`(デフォルトのタイムゾーンのシステム・クロックから現在の時間を取得)、`of`(時、分、必要に応じて秒、ナノ秒からインスタンス取得。時分/時分秒/時分秒ナノ秒のオーバーロード)、`parse`(テキスト文字列からインスタンス取得。DateTimeFormatter指定も可)、`until`(もう一方の時間までの時間量を指定単位で計算)。
- 加算系: `plus(TemporalAmount)`、`plusHours`、`plusMinutes`、`plusSeconds`、`plusNanos`(いずれも指定を加算したコピーを返す)。
- 設定系: `with(TemporalField, long)`、`withHour`、`withMinute`、`withSecond`、`withNano`(いずれも値を変更したコピーを返す)。
- オブジェクト取得は`new`ではなく `LocalTime.of()` メソッドを使用(コンストラクタでの`new`はコンパイルエラー)。時間は24時間表記で、65分や24時、-30秒といった不自然な数値を指定すると実行時エラーになる。
- オブジェクトは不変。 `plusHours()` などを使うと指定時刻を示す新しいオブジェクトを返すが、もとのオブジェクトが保持する時刻は変わらない。
- `equals` メソッドはナノ秒まで調べるため、ナノ秒が違えば`false`になる。時刻比較では注意が必要。

## 10-4. LocalDateクラス
- JDK 8で追加された日付を扱うクラス。ISO-8601暦体系のタイムゾーンのない日付(例: 2016-12-31)を扱う。日付を表す不変オブジェクトで、曜日や「年の週番号」など他の日付フィールドにもアクセスできる。
- 主なメソッド: `format`、`from`、`now`(現在の日付を取得)、`of(年, 月(int or Month), 日)`(インスタンス取得)、`parse`(2007-12-03などのテキストからインスタンス取得、DateTimeFormatter指定も可)、`until(ChronoLocalDate)`(この日付からもう一方の日付までの期間を`Period`として計算)。
- 加算系: `plus(TemporalAmount)`、`plusDays`、`plusMonths`、`plusWeeks`、`plusYears`。
- オブジェクト取得は`new`ではなく `LocalDate.of()` メソッドを使用。0月や32日といった不自然な数値は実行時エラーになる。
- オブジェクトは不変。 `plusDays()` を使うともとのオブジェクトが保持する日付は変わらない。
- `Period` を使うと日付までの期間を取得できる(例: `now.until(tomorrow)` の結果 `p.getDays()` は1。Periodの文字列表記はP1D)。

## 10-5. LocalDateTimeクラス
- JDK 8で追加された日付/時間を扱うクラス。ISO-8601暦体系のタイムゾーンのない日付/時間(例: 2016-10-31T12:34:56)を扱う。日付/時間を表す不変オブジェクトで、ナノ秒の精度まで表される。
- 主なメソッド: `format`、`from`、`now`、`of`(年月日時分(秒)(ナノ秒)の組み合わせ、または `LocalDate` と `LocalTime` を引数に取るオーバーロード)、`parse`(2007-12-03T10:15:30などのテキストから取得、DateTimeFormatter指定も可)、`until`。
- 加算系: `plus`、`plusYears`、`plusMonths`、`plusWeeks`、`plusDays`、`plusHours`、`plusMinutes`、`plusSeconds`、`plusNanos`。
- 設定系: `with(TemporalAdjuster)`、`with(TemporalField, long)`、`withYear`、`withMonth`、`withDayOfYear`、`withDayOfMonth`、`withHour`、`withMinute`、`withSecond`、`withNano`。
- オブジェクト取得は`new`ではなく `LocalDateTime.of()` を使用。オーバーロードで年月日時分秒ナノ秒7つ、6つ、5つ、`LocalDate` + `LocalTime` 指定などがある。13月や32日、65分や24時、-30秒といった不自然な数値は実行時エラー。
- オブジェクトは不変。 `equals` はナノ秒まで比較する(LocalTimeと同様の注意)。

## 10-6. まとめ(章の要点の再掲)
java.timeパッケージ(Java 8から導入された日付や時刻を扱うパッケージ)、LocalDateクラス(日付を扱う)、LocalTimeクラス(時刻を扱う)、LocalDateTimeクラス(日付と時刻を扱う)。いずれも`new`せずファクトリメソッド(`of` / `now` / `parse`)でインスタンスを取得し、オブジェクトは不変。
