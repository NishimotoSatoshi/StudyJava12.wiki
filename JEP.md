## OpenJDK

[JDK 12](https://openjdk.java.net/projects/jdk/12/)

### 189: Shenandoah: A Low-Pause-Time Garbage Collector (Experimental)

停止時間が短いガベージコレクターを実装。

### 230: Microbenchmark Suite

### 325: Switch Expressions (Preview)

[サンプルコード](https://github.com/NishimotoSatoshi/StudyJava12/blob/master/src/jp/co/opst/s029817/study/java12/jep/Jep325.java)

switch式。"JEP 354: Switch Expressions (Preview)" に更新された。

現在はプレビューなので、使用する時は、プレビューを有効にするスイッチをコンパイラに指定する必要がある。
Eclipseの場合は、プロジェクト・プロパティのJavaコンパイラにある「プレビュー機能を有効にする」にチェックを入れればよい。
また、プレビュー警告が発生するが、`@SuppressWarnings("preview")` で抑制することができる。

* `null` を検査することはできない。
* `default` の指定は必須。
* 各ケースは完全に独立しているので、`break` は記述しない。
* 複数の値に対応するケースを記述する時は、`case` に複数の値をカンマで区切って列挙する。

### 334: JVM Constants API

### 340: One AArch64 Port, Not Two

### 341: Default CDS Archives

### 344: Abortable Mixed Collections for G1

### 346: Promptly Return Unused Committed Memory from G1
