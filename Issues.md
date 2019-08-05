## JDK-8046179

> JEP 189: Shenandoah: A Low-Pause-Time Garbage Collector (Experimental)

## JDK-8050952

> JEP 230: Microbenchmark Suite

## JDK-8078541

> Create hotspot unit test docs page

## JDK-8190269

> JEP 344: Abortable Mixed Collections for G1

## JDK-8192963

> JEP 325: Switch Expressions (Preview)

## JDK-8201652

> [TEST] rewrite com/sun/jdi serviceability shell tests to java version

## JDK-8203252

> JEP 334: JVM Constants API

## JDK-8204089

> JEP 346: Promptly Return Unused Committed Memory from G1

## JDK-8204247

> JEP 341: Default CDS Archives

## JDK-8206986

> Compiler support for Switch Expressions (Preview)

## JDK-8207405

> Compiler Tree API support for Switch Expressions (Preview)

## JDK-8207954

> Data for --release 11

## JDK-8209093

> JEP 340: One AArch64 Port, Not Two

## JDK-8209323

> JEP-JDK-8209093: SQE Test Plan for One AArch64 Port, Not Two

## JDK-8209418

> Synchronize test/jdk/sanity/client/lib/jemmy with code-tools/jemmy/v2

## JDK-8209494

> Create a test for SwingSet3 InternalFrameDemo

## JDK-8209499

> Create test for SwingSet3 EditorPaneDemo

## JDK-8209789

> Synchronize test/jdk/sanity/client/lib/jemmy with code-tools/jemmy/v2

## JDK-8209993

> Create a test for SwingSet3 ToolTipDemo

## JDK-8210052

> Enable testing for all the available look and feels in SwingSet3 demo tests

## JDK-8210055

> Enable different look and feel tests in SwingSet3 demo tests

## JDK-8210056

> Enable different look and feel tests in SwingSet3 demo test TextFieldDemoTest

## JDK-8210057

> Enable different look and feels in SwingSet3 demo test InternalFrameDemoTest

## JDK-8210910

> Create test for FileChooserDemo

## JDK-8210948

> Doc changes in Jstack, Jmap and similar tools

## JDK-8210994

> Create test for SwingSet3 FrameDemo

## JDK-8211160

> Handle different look and feels in JInternalFrameOperator

## JDK-8211443

> Enable different look and feels in SwingSet3 demo test SplitPaneDemoTest

## JDK-8212897

> Some improvements in the EditorPaneDemotest

## JDK-8213147

> Set up JDK edelivery, MOS and Escrow bundles creation process for jdk12

## JDK-8213168

> Enable different look and feel tests in SwingSet3 demo test FileChooserDemoTest

## JDK-8213592

> Misaligned code in globals.hpp after 8211845

## JDK-8214075

> [BACKOUT] 8214007: Fix sun.awt.nativedebug on X11 platforms

## JDK-8214196

> Introduction

## JDK-8214197

> New Features

以下、Descriptionの機械翻訳。

> この節では、Java SE 12およびJDK 12の拡張機能について説明します。
> 場合によっては、説明から、問題または変更に関する追加の詳細情報へのリンクが提供されます。
> ここで説明しているAPIは、Oracle JDKに付属しているものです。
> これには、Java SE 12プラットフォームの完全な実装と、Javaアプリケーションの開発、デバッグ、
> および監視をサポートするための追加のJava APIが含まれています。
> Java SE 12およびJDK 12の重要な機能拡張および新機能に関する情報の他の情報源は
> [Java SE 12（JSR 386）](http://cr.openjdk.java.net/~iris/se/12/latestSpec/) です。
> プラットフォーム仕様。JavaSE 11とJava SE 12の間で行われた仕様の変更を文書化しています。
> この文書には、仕様に対する変更でもある新機能および機能拡張の説明が含まれています。
> また、JDK 12への移行時に発生する可能性のある互換性の問題についても説明しています。

## JDK-8214198

> Deprecated Features and Options

## JDK-8214199

> Removed Features and Options

## JDK-8214200

> Other Notes

## JDK-8214491

> Upgrade to JLine 3.9.0

## JDK-8215489

> Remove String::align

String::alignの実装を行わない。

文字列をマルチラインで解釈し、各行のインデント関係を維持したまま、
可能な限りインデントスペースを削除するメソッドを実装する予定だったが、
これを実装しないことにした。

## JDK-8215681

> Remove compiler support for Raw String Literals from JDK 12

Raw文字列リテラルは、Java12ではサポートしない。

## JDK-8217425

> MOS Upload set-up through Hudson for JDK 12
