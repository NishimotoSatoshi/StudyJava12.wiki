## JDK-8078541

> Create hotspot unit test docs page
>
> ホットスポットで単体テストフレームワークを使用する方法については、ドキュメントを用意する必要があります。
> openjdk wikiで。

## JDK-8201652

> [TEST] rewrite com/sun/jdi serviceability shell tests to java version
>
> シェルテストはエラーが発生しやすく、デバッグが困難であることが知られています。
> さらに、ほとんどの場合、シェルスクリプトパーツはあまり機能しないため、
> Javaバージョンに書き換える必要があります。

## JDK-8206986

> Compiler support for Switch Expressions (Preview)
>
> このタスクは、JEP 325: Switch Expressionsに必要なコード変更を扱います。

## JDK-8207405

> Compiler Tree API support for Switch Expressions (Preview)
>
> JEP 325: Switch Expressionsをサポートするには、javac Compiler Tree APIを強化する必要があります。

## JDK-8207954

> Data for --release 11
>
> javacは--release 11をサポートする必要があります。
> これは、NestHostおよびNestMembers属性のサポートと、JDK 11の新しい履歴データのサポートを追加することを意味します。

## JDK-8209418

> Synchronize test/jdk/sanity/client/lib/jemmy with code-tools/jemmy/v2
>
> [jdk/.../jemmy/src](http://hg.openjdk.java.net/jdk/jdk/file/tip/test/jdk/sanity/client/lib/jemmy/src)を
> [code-tools/jemmy/v2/file/tip/src](http://hg.openjdk.java.net/code-tools/jemmy/v2/file/tip/src)と同期します。
> 
> これには、次の5つのタスクが含まれます。
> 
> * [CODETOOLS-7901960](https://bugs.openjdk.java.net/browse/CODETOOLS-7901960)
>   * MacでJFileChooserOperator.selectFile(..)がNullPointerExceptionをスローする
> * [CODETOOLS-7902172](https://bugs.openjdk.java.net/browse/CODETOOLS-7902172)
>   * Jemmy v2の著作権ヘッダーにクラスパス例外はありません。コード
> * [CODETOOLS-7902202](https://bugs.openjdk.java.net/browse/CODETOOLS-7902202)
>   * [macosx] Jemmy JInternalFrameOperator：API OS Maximize()、demaximize()、iconify()がMac OSxでNullPointerExceptionで失敗する
> * [CODETOOLS-7902260](https://bugs.openjdk.java.net/browse/CODETOOLS-7902260)
>   * jemmyでプラットフォームクラスを使用してオペレーティングシステムをチェックする
> * [CODETOOLS-7902156](https://bugs.openjdk.java.net/browse/CODETOOLS-7902156)
>   * JEditorPaneOperatorでclickOnReference(reference) APIを実装します

## JDK-8209494

> Create a test for SwingSet3 InternalFrameDemo
>
> 自動化するシナリオ:
> 
> * アプリケーションを起動する。
> * 内部フレームのタイトルを確認します。
> * 内部フレームの境界を確認します。
> * フレームを確認してください: isMaximizable()
>   * フレームを最大化し、最大化されているかどうかを確認します。
>   * フレームの最大化を解除し、フレームが最大化解除されているかどうかを確認します。
> * フレームを確認してください: isIconifiable()
>   * フレームをアイコン化し、アイコン化されているかどうかを確認します。
>   * フレームのアイコン化を解除し、それがアイコン化解除されているかどうかを確認します。
> * フレームを確認してください: isResizable()
>     * フレームのサイズを変更し、新しいサイズにサイズ変更されているかどうかを確認します。
>     * フレームを新しい場所に移動して、新しい場所に移動したかどうかを確認します。
> * フレームをチェック: isClosable()
>     * フレームを閉じて、閉じているかどうかを確認します。
> * さまざまなプロパティ(サイズ変更可能、クローズ可能、アイコン化可能、最大化可能)および対応するプロパティ(isResizable()、isClosable()、isIconifiable()、isMaximizable())でフレームを作成します。
>     * メインフレームのサイズを変更し、最小化し、内部フレームに影響するかどうかを確認します。

## JDK-8209499

> Create test for SwingSet3 EditorPaneDemo
>
> 自動化するシナリオ:
>
> 1）デモをロードする。
> 2）別のページをナビゲートし、対応するページがロードされていることを確認します。

## JDK-8209789

> Synchronize test/jdk/sanity/client/lib/jemmy with code-tools/jemmy/v2
>
> [jdk/.../jemmy/src](http://hg.openjdk.java.net/jdk/jdk/file/tip/test/jdk/sanity/client/lib/jemmy/src)を
> [code-tools/jemmy/v2/file/tip/src](http://hg.openjdk.java.net/code-tools/jemmy/v2/file/tip/src)と同期します。
> 
> これには、次の2つのタスクが含まれます。
> 
> * [CODETOOLS-7902288](https://bugs.openjdk.java.net/browse/CODETOOLS-7902288)
>   * ComponentOperatorにwaitComponentLocationOnScreenを実装する
> * [CODETOOLS-7902278](https://bugs.openjdk.java.net/browse/CODETOOLS-7902278)
>   * JToolTipOperatorをjemmyで実装する。

## JDK-8209993

> Create a test for SwingSet3 ToolTipDemo
>
> 自動化するシナリオ：
>
> 1. plainToolTipRegionにツールヒントを表示する。
> 2. ツールチップが表示されているかどうかを確認します。
> 3. ツールヒントのテキストを確認する。
> 4. ツールチップの場所を確認します。
> 5. ユーザーの操作後にツールヒントがなくなったかどうかを確認する。
> 6. htmlToolTipRegionに対して手順1、2、3、4、5を繰り返します。
> 7. styledToolTipRegionに対してステップ1、2、3、4、5を繰り返します。
> 8. フレームのサイズを半分に変更し、手順6を繰り返します。

## JDK-8210052

> Enable testing for all the available look and feels in SwingSet3 demo tests
>
> 次のSwingSet3デモテストで、使用可能なすべてのルックアンドフィールのテストを有効にします:
> 
> * ButtonDemoScreenshotTest.java 
> * ButtonDemoTest.java 
> * ComboBoxDemoTest.java 
> * ListDemoTest.java 
> * OptionPaneDemoTest.java 
> * ProgressBarDemoTest.java 
> * ScrollPaneDemoTest.java 
> * SpinnerDemoTest.java 
> * TabbedPaneDemoTest.java 
> * TableDemoTest.java 
> * ToggleButtonDemoTest.java 
> * TreeDemoTest.java

## JDK-8210055

> Enable different look and feel tests in SwingSet3 demo tests
>
> 次のSwingSet3デモテストでさまざまなルックアンドフィールテストを有効にします:
>
> * DialogDemoTest.java 
> * WindowDemoTest.java 
> * SwingSet2DemoTest.java 

## JDK-8210056

> Enable different look and feel tests in SwingSet3 demo test TextFieldDemoTest
>
> ```
> FAILED: test("javax.swing.plaf.nimbus.NimbusLookAndFeel") 
> org.netbeans.jemmy.TimeoutExpiredException: Wait "Passwords not to match" state to be reached (ComponentOperator.WaitStateTimeout) 
> at org.netbeans.jemmy.Waiter.waitAction(Waiter.java:208) 
> 
> FAILED: test("com.sun.java.swing.plaf.motif.MotifLookAndFeel") 
> org.netbeans.jemmy.TimeoutExpiredException: Wait "Passwords not to match" state to be reached (ComponentOperator.WaitStateTimeout) 
> at org.netbeans.jemmy.Waiter.waitAction(Waiter.java:208) 
> ```

## JDK-8210057

> Enable different look and feels in SwingSet3 demo test InternalFrameDemoTest
>
> Motif L＆Fでは、以下の例外で失敗します:
> 
> ```
> Error: 
> "Wait for "JComponent with tool tip "Minimize"" subcomponent to be displayed (ComponentOperator.WaitComponentTimeout)" action has not been produced in 60008 milliseconds 
> org.netbeans.jemmy.TimeoutExpiredException: Wait for "JComponent with tool tip "Minimize"" subcomponent to be displayed (ComponentOperator.WaitComponentTimeout) 
> at org.netbeans.jemmy.Waiter.waitAction(Waiter.java:208) 
> ```
> 
> Nimbus、Windows、およびWindows Classicでは、以下の例外で失敗します:
> 
> ```
> org.netbeans.jemmy.TimeoutExpiredException: Wait "org.netbeans.jemmy.operators.Operator$$Lambda$13/1100767002@6d2a209c" state to be reached (ComponentOperator.WaitStateTimeout) 
> at org.netbeans.jemmy.Waiter.waitAction(Waiter.java:208) 
> ```

## JDK-8210910

> Create test for FileChooserDemo
>
> 1. テストファイルduke.jpgをTEST_WORK_DIR/Imageディレクトリにコピーします。
> 2. 画像選択ボタンを押します。
> 3. JFileChooserが開くのを待ちます。
> 4. ホームボタンを使用してホームディレクトリに移動する。
> 5. ホームディレクトリへのナビゲーションを確認する。
> 6. 元のディレクトリに戻る。
> 7. レベルアップボタンを使用して1レベル上に移動し、ナビゲーションを確認してから、サブディレクトリをスクラッチします。
> 8. コピーしたテストファイル（duke.jpg）を選択します。
> 9. 画像選択ボタンを押します。
> 10. 画像の動作を確認する。
> 11. プレビューで選択を押す。
> 12. 画像の動作を確認する。

## JDK-8210948

> Doc changes in Jstack, Jmap and similar tools
>
> JDK 9以前は、SAとAttach apiベースのJ*ツールの両方を同じコマンドから起動できました。
> つまり、(jdk)/bin/jstackは、プロセスへのアタッチとコアファイルの両方に使用できます。
> 
> JDK 9以降、SAツールはJhsdbと呼ばれる共通のランチャーの下に移動されました。
> これで、アタッチAPIベースのツールまたはSAベースのツールのいずれかを使用してプロセスにアタッチできます。
> SAベースのツールを使用してコアファイルに添付できます。
> しかし、この違いはドキュメントで明らかにされていないと思います (さらなる検証が必要です)。
> これに言及し、ユーザーとこれらのツールの違いについても話す必要があります。
> 
> ドキュメントでは、(jdk)/bin/jstackを[コアファイル](https://docs.oracle.com/javase/10/troubleshoot/diagnostic-tools.htm#JSTGD213)で使用できることを誤って示唆しています。
> これは、このようなすべてのツールで修正する必要があります。
> 
> これを包括的タスクとして使用し、これらのアイテムのドキュメントバグをさらに開きます。

## JDK-8210994

> Create test for SwingSet3 FrameDemo
>
> 自動化するシナリオ：
> 
> 1. 内部フレームの可視性をアサートします。
> 2. ボタン「Toolbr Button」のアクションリスナーを追加し、アクションが発生しているかどうかを確認します。
> 3. メニューバーを取得し、メニューとメニュー項目の数、およびその名前をアサートします。
> 4. メニュー項目にアクションを追加し、メニューを選択してアクションが実行されているかどうかを確認します。
> 5. 追加されたラベルが存在するかどうかをアサートします。フレームの青い内部の色をアサートすることもできます。
> 6. フレームをアイコン化し、アイコン化されたステータスをアサートします。
> 7. フレームのアイコン化を解除し、アイコン化されたステータスをアサートします。
> 8. フレームを最大化し、フレームステータスをアサートします。
> 9. フレームのサイズを元のサイズに変更し、ステータスをアサートします。ここに3つのことを置きたいと思います。
>   * a. フレームの元のサイズに戻す。
>   * b. フレームのサイズを変更する。
>   * c. フレームを移動する。
> 10. フレームを閉じて、フレームの可視性をアサートします。
> 11.「Show JFrame」ボタンを押して、フレームの可視性をアサートします。
> 12. [フレームビジー]チェックボックスをオンにして、フレームガラスペインの可視性とカーソルのタイプをアサートします。
> 13. [フレームビジー]チェックボックスをオフにして、フレームガラスペインの可視性とカーソルのタイプをアサートします。また、既に表示されているときに「Show JFrame」を押しても新しいフレームが開かないことを断言できます。

## JDK-8211160

> Handle different look and feels in JInternalFrameOperator
>
> さまざまなL&Fには複数の問題があります。
> Motif L&Fの場合:
> 
> * JInternalFrameには、ボタンを最小化および最大化するためのツールチップテキストがありません。
> * 閉じるボタンはありません。
> 
> Nimbus、Motif、およびWindows Classic L&Fの場合:
> 
> * デスクトップアイコンを2回押して、以前の状態に復元する必要があります。
> 
> GTK L&F:
> 
> * デッドロックの問題があります
> * 一部のコンストラクターの呼び出し中にClassCastExceptionがあります

## JDK-8211443

> Enable different look and feels in SwingSet3 demo test SplitPaneDemoTest
>
> ```
> test SplitPaneDemoTest.test("com.sun.java.swing.plaf.gtk.GTKLookAndFeel"): failure
>
> org.netbeans.jemmy.TimeoutExpiredException: Wait Any javax.swing.JButton loaded (ComponentOperator.WaitComponentTimeout)
>     at org.netbeans.jemmy.Waiter.waitAction(Waiter.java:208)
> ```

## JDK-8212897

> Some improvements in the EditorPaneDemotest
>
> 1. Nimbus L&Fでは、背景色は白ではありませんが、JEditorPaneでは、画像が利用できない場合は常に白の背景になります。そのため、ピクセルカラーチェックを背景色ではなく白に変更します。
> 2. キャプチャされた画像にassertNotBlackチェックを追加します。そうでない場合、テストは画像全体も黒になります。

## JDK-8213147

> Set up JDK edelivery, MOS and Escrow bundles creation process for jdk12
>
> jdk12 b31用のjdk eDeliveryバンドル作成プロセスのセットアップ
> https://java.se.oracle.com/artifactory/re-release-local/jdk/12
> GAビルドはまだTBDです

## JDK-8213168

> Enable different look and feel tests in SwingSet3 demo test FileChooserDemoTest
>
> さまざまなL&Fには複数の問題があります。
> 
> GTKおよびMotif L&F:
> 
> 1. JDK実装には2つのJListがあります。1つはフォルダーをリストし、2つ目はファイルをリストしますが、現在のJFileChooserOperator実装はこれを考慮していません。ファイルをリストするJListは1つだけです。
> 2. 開くボタンのテキストは「OK」であり、「OPEN」ではありません。
> 
> Aqua、GTK、Motif L&F:
> 
> 1. [ホームに戻る]、[レベルを上げる]ボタン、リストビューおよび詳細ビューの機能は使用できません。
> 
> WindowsおよびWindows Classic L&F:
> 
> 1. [ホームに戻る]ボタンはありませんが、デスクトップに移動するためのトグルボタンがあります。 Windowsプラットフォームでは、[Go Home]ボタンは通常（メタルおよびnimbus L&Fで）デスクトップのみに移動します。
> 2. リストビューと詳細ビューは、トグルボタンではなく、JDKのポップアップメニュー項目として実装されます。

## JDK-8213592

> Misaligned code in globals.hpp after 8211845
>
> JDK-8211845: A new switch to control verbosity of hs-err filesはglobals.phpのコードの位置をずらしました。

## JDK-8214075

> [BACKOUT] 8214007: Fix sun.awt.nativedebug on X11 platforms
>
> これにより、Solarisビルドが破損します。

## JDK-8214196

> Introduction
>
> これらのノートでは、重要な変更、機能強化、削除されたAPIと機能、廃止予定のAPIと機能、およびJDK 12とJava SE 12に関するその他の情報について説明します。
> 場合によっては、説明から、問題または変更に関する追加の詳細情報へのリンクが提供されます。
> 
> このページは、[Java SE 12 (JSR 386)](http://cr.openjdk.java.net/~iris/se/12/latestSpec/) プラットフォーム仕様に記載されている説明と重複していません。
> すべての仕様が変更され、削除された、または廃止予定のAPIおよびここで説明されていない機能の識別も含まれる場合があります。
> Java SE 12 (JSR 386) 仕様には、以下へのリンクがあります。
> 
> - **Annex 1:** 完全な [Java SE 12 API仕様](http://cr.openjdk.java.net/~iris/se/12/latestSpec/api/index.html)。
> - **Annex 2:** [アノテーション付きAPI仕様](http://cr.openjdk.java.net/~iris/se/12/latestSpec/apidiffs/overview-summary.html) Java SE 11との正確な違いを示しています。これらの変更に関する有益な背景は、このリリースで承認された変更仕様要求のリストにあります。
> - **Annex 3:** [Java12言語仕様](http://cr.openjdk.java.net/~iris/se/12/latestSpec/java-se-12-annex-3.html)、[Java仮想マシン仕様](http://cr.openjdk.java.net/~iris/se/12/latestSpec/java-se-12-annex-3.html)。Java SE 12 Editionsには、Java SE 11 Editions以降に行われたすべての修正と説明、および新機能の追加が含まれています。
> 
> このページに記載されている項目だけでなく、その文書の内容にも注意する必要があります。
> 
> このリリースノートページの説明には、JDK 12への移行時に発生する可能性のある互換性の問題も含まれています。
> OpenJDK wikiの[互換性の種類](https://wiki.openjdk.java.net/display/csr/Kinds+of+Compatibility) ページでは、
> これらの説明で使用されているJavaプログラムの3種類の潜在的な互換性の問題を特定しています。
> 
> - **ソース:** ソース互換性により、既存のソースコードをエラーなしでコンパイルすることができます。
> - **バイナリ:** バイナリ互換性は、[Java言語仕様](http://cr.openjdk.java.net/~iris/se/12/latestSpec/java-se-12-annex-3.html) で既存のクラスファイルをエラーなくリンクする機能を維持するものとして定義されています。
> - **動作:** 動作互換性には、実行時に実行されるコードの意味が含まれます。
> 
> 互換性に関する一般的な情報については、JDK 12でクローズされたCSRのリストについては[JDK 12に対して承認されたCSR](https://bugs.openjdk.java.net/issues/?jql=project%20%3D%20JDK%20AND%20issuetype%20%3D%20CSR%20AND%20status%20%3D%20Closed%20AND%20resolution%20%3D%20Approved%20AND%20fixVersion%20%3D%20%2212%22)を、
> OpenJDK wikiの[互換性 & 仕様レビュー (CSR)](https://wiki.openjdk.java.net/display/csr/Main)ページを参照してください。

## JDK-8214197

> New Features
> 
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
>
> Java SE 12およびJDK 12で廃止予定のAPI、機能、およびオプションに関する追加の情報源には、次のものがあります。
> 
> - [廃止予定のAPIページ (API仕様)](http://cr.openjdk.java.net/~iris/se/12/latestSpec/api/deprecated-list.html)は、Java SE 12で廃止予定のものも含め、廃止予定のすべてのAPIを識別します。
> - [Java SE 12 (JSR 386) 仕様](http://cr.openjdk.java.net/~iris/se/12/latestSpec/)では、Java SE 11とJava SE 12の間で行われた仕様への変更が文書化されています。
> - [JEP 277: 強調された廃止予定](http://openjdk.java.net/jeps/277)は、非推奨ポリシーの詳細な説明を提供します。この文書に記載されている更新されたポリシーに注意する必要があります。
> 
> このリリースノートのページに記載されている項目だけでなく、それらのドキュメントの内容にも注意する必要があります。
> 
> 廃止予定のAPIの説明には、`forRemoval = true` および `forRemoval = false` という廃止予定の警告への参照が含まれる場合があります。
> `forRemoval = true` というテキストは、廃止予定のAPIが次のメジャーリリースから削除される可能性があることを示しています。
> `forRemoval = false` というテキストは、廃止予定のAPIは次のメジャーリリースから削除される予定はありませんが、将来のリリースで削除される可能性があることを示しています。
> 
> 以下の説明では、JDK 12への移行時に発生する可能性のある互換性の問題も識別しています。
> JDK12でクローズされたCSRのリストについては、[JDK 12で承認されたCSR](https://bugs.openjdk.java.net/issues/?jql=project%20%3D%20JDK%20AND%20issuetype%20%3D%20CSR%20AND%20status%20%3D%20Closed%20AND%20resolution%20%3D%20Approved%20AND%20fixVersion%20%3D%20%2212%22)を参照してください。

`Deprecated` アノテーションに `forRemoval` メンバーが追加された。省略時は `false`。
`forRemoval = true` が指定された場合は、次のメジャーバージョンで削除されることを示す。

## JDK-8214199

> Removed Features and Options
>
> この節では、Java SE 12およびJDK 12で削除されたAPI、機能、およびオプションについて説明します。
> ここで説明しているAPIは、Oracle JDKに付属しているものです。
> これには、Java SE 12プラットフォームの完全な実装と、Javaアプリケーションの開発、デバッグ、および監視をサポートするための追加のJava APIが含まれています。
> Java SE 12およびJDK 12の重要な機能拡張および新機能に関する情報のもう1つの情報源は、[Java SE 12 (JSR 386)](http://cr.openjdk.java.net/~iris/se/12/latestSpec/)プラットフォーム仕様です。
> これは、Java SE 11とJava SE 12の間で行われた仕様の変更を文書化したものです。
> このドキュメントには、削除されたAPIとここで説明されていない機能の識別が含まれています。
> 以下の説明では、JDK 12への移行時に発生する可能性のある互換性の問題も特定されている可能性があります。
> JDK 12でクローズされたCSRのリストについては、[JDK 12に対して承認されたCSR](https://bugs.openjdk.java.net/issues/?jql=project%20%3D%20JDK%20AND%20issuetype%20%3D%20CSR%20AND%20status%20%3D%20Closed%20AND%20resolution%20%3D%20Approved%20AND%20fixVersion%20%3D%20%2212%22)を参照してください。

## JDK-8214200

> Other Notes
>
> 以下の注記では、このリリースに関する追加の変更点と情報について説明しています。
> 場合によっては、以下の説明で、問題または変更に関する追加の詳細情報へのリンクが提供されます。

## JDK-8214491

> Upgrade to JLine 3.9.0
>
> JLineの内部バージョンは3.9.0にアップグレードする必要があります。

## JDK-8215489

> Remove String::align
>
> String::alignは、JDK 12からJEP 326: Raw String Literals (Preview) を廃止することで必要なくなりました。

文字列をマルチラインで解釈し、各行のインデント関係を維持したまま、可能な限りインデントスペースを削除する、
というメソッドが実装される予定だったが、中止された。

## JDK-8215681

> Remove compiler support for Raw String Literals from JDK 12
>
> JDK 12からJEP 326: Raw String Literals (Preview) が廃止されたため、
> 仕様をサポートするためにjavacに導入されたコードを削除する必要があります。

## JDK-8217425

> MOS Upload set-up through Hudson for JDK 12
>
> JDK 12のMOSアップロード用のMOSアップロードツールにJDK 12を追加する必要がある。
