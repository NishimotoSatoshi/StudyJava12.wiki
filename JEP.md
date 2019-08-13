## JEP 189

> Shenandoah: A Low-Pause-Time Garbage Collector (Experimental)

「2GBでも200GBでも停止時間が変わらない」というのが売りの、
停止時間が短いガベージコレクターが追加された。

## JEP 230

> Microbenchmark Suite

JDKにJMHが含められた。

## JEP 325

> Switch Expressions (Preview)

[サンプルコード](https://github.com/NishimotoSatoshi/StudyJava12/blob/master/src/jp/co/opst/s029817/study/java12/jep/Jep325.java)

switch式。現在は "JEP 354: Switch Expressions (Preview)" に更新されている。

現在はプレビューなので、使用する時は、プレビューを有効にするスイッチをコンパイラに指定する必要がある。
Eclipseの場合は、プロジェクト・プロパティのJavaコンパイラにある「プレビュー機能を有効にする」にチェックを入れればよい。
また、プレビュー警告が発生するが、`@SuppressWarnings("preview")` で抑制することができる。

* `null` を検査することはできない。
* 取りうる全てのケースを網羅する必要がある。
    * よって、ほとんどの場合において `default` の指定が必要。
    * 全てのケースを `case` で網羅した場合、`default` の指定は不要。指定した場合はデッドコードになる。
* ケースの結果は、`->` または `break` で記述する。
    * `->` で記述する場合は、`case 1 -> "one";` `default -> "other";` のように記述する。
    * `break` で記述する場合は、`case 1: break "one";` `default: break "other";` のように記述する。
    * 1つのswitch式で、`->` と `break` を混合することはできない。どちらかのみを採用する。
* 複数の値に対応するケースを記述する時は、`case 1, 2, 3` というように、複数の値をカンマで区切って列挙する。

## JEP 334

> JVM Constants API

Java11で追加されたDynamic Class-File Constantsについて、それを扱うためのAPIが追加された。

## JEP 340

> One AArch64 Port, Not Two

ARM64bit用のPortとして、ふたつのソースコードがあったので、ひとつにまとめられた。

## JEP 341

> Default CDS Archives

`classes.jsa` が最初からJDKに含まれるようになり、デフォルトでCDSが使われるようになった。

## JEP 344

> Abortable Mixed Collections for G1

Mixed GCが停止可能になった。

## JEP 346

> Promptly Return Unused Committed Memory from G1

アイドル状態になった時、JavaヒープメモリをOSに返すようになった。
