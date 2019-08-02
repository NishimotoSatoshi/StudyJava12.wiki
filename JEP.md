オリジナルは[OpenJDK 12](https://openjdk.java.net/projects/jdk/12/)を参照すること。

## 189: Shenandoah: A Low-Pause-Time Garbage Collector (Experimental)

「2GBでも200GBでも停止時間が変わらない」というのが売りの、
停止時間が短いガベージコレクターが追加された。

## 230: Microbenchmark Suite

JDKにJMHが含められた。

## 325: Switch Expressions (Preview)

[サンプルコード](https://github.com/NishimotoSatoshi/StudyJava12/blob/master/src/jp/co/opst/s029817/study/java12/jep/Jep325.java)

switch式。現在は "JEP 354: Switch Expressions (Preview)" に更新されている。

現在はプレビューなので、使用する時は、プレビューを有効にするスイッチをコンパイラに指定する必要がある。
Eclipseの場合は、プロジェクト・プロパティのJavaコンパイラにある「プレビュー機能を有効にする」にチェックを入れればよい。
また、プレビュー警告が発生するが、`@SuppressWarnings("preview")` で抑制することができる。

* `null` を検査することはできない。
* 取りうる全ての値を網羅する必要がある。よってほとんどの場合において `default` の指定が必要。
    * 全ての値をケースで網羅した場合は、`default` の指定は不要。指定した場合はデッドコードになる。
* 各ケースは完全に独立するので、`break` は記述しない。
* 複数の値に対応するケースを記述する時は、`case` に複数の値をカンマで区切って列挙する。

## 334: JVM Constants API

Java11で追加されたDynamic Class-File Constantsについて、それを扱うためのAPIが追加された。

## 340: One AArch64 Port, Not Two

ARM64bit用のPortとして、ふたつのソースコードがあったので、ひとつにまとめられた。

## 341: Default CDS Archives

`classes.jsa` が最初からJDKに含まれるようになり、デフォルトでCDSが使われるようになった。

## 344: Abortable Mixed Collections for G1

Mixed GCが停止可能になった。

## 346: Promptly Return Unused Committed Memory from G1

アイドル状態になった時、JavaヒープメモリをOSに返すようになった。
