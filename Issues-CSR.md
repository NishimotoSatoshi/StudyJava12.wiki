## JDK-8188147

> Compact Number Formatting support

[サンプルコード](https://github.com/NishimotoSatoshi/StudyJava12/blob/master/src/jp/co/opst/s029817/study/java12/issue/Jdk8188147.java)

10の3乗から10の12乗までの数を、ロケールに合わせて短縮する。
短縮には `LONG` と `SHORT` が存在するが、日本語の場合は違いがない。
また、日本語の場合、「千」が使用されない。

## JDK-8192975

> Add an SPI to allow custom DNS resolution of LDAP endpoints

## JDK-8193887

> Allow user provided ObjectInputFilter in SealedObject and SignedObject

## JDK-8200435

> String::align, String::indent

[サンプルコード](https://github.com/NishimotoSatoshi/StudyJava12/blob/master/src/jp/co/opst/s029817/study/java12/issue/Jdk8200435.java)

JEP 326: Raw String Literals (Preview) によって追加されたメソッド。
しかし、`String::align` は JDK-8215489: Remove String::align によって廃止され、
`String::indent` のみ追加された。

`String::indent` は、文字列をマルチラインで解釈し、行先頭に空白を追加・削除する。
削除する場合、タブも空白とみなすが、空白に展開はせず、1文字として削除する。
なお、マルチラインの解釈は `\r\n` `\n` ともに対応するが、
処理後の文字列は `\n` に統一される。

## JDK-8200460

> Add javadoc command-line option to fail on warnings

## JDK-8202302

> (fs) New Files.mismatch method for comparing files

[サンプルコード](https://github.com/NishimotoSatoshi/StudyJava12/blob/master/src/jp/co/opst/s029817/study/java12/issue/Jdk8202302.java)

2つのファイルの内容を比較し、最初に差異のあった個所のバイト数を求めるユーティリティが追加された。

## JDK-8202590

> Customizing the generation of a PKCS12 keystore

## JDK-8203316

> Provide a mechanism to make system's security manager immutable

## JDK-8203494

> Improve javadoc tag specification.

## JDK-8203703

> String::transform

[サンプルコード](https://github.com/NishimotoSatoshi/StudyJava12/blob/master/src/jp/co/opst/s029817/study/java12/issue/Jdk8203703.java)

String に、引数に指定された関数を自分自身に適用する、というメソッドが追加された。

これを使用すれば、例えば文字列に複数のメソッドを適用するという場合、従来であれば、

```java
second(first("abc"))
```

と記述するところを、

```java
"abc".transform(this::first).transform(this::second)
```

と記述することもできる。
これによって、メソッドの入れ後を展開し、適用する順番に記述することが可能になった。

## JDK-8204192

> ChaCha20 and Poly1305 Cipher Suites

## JDK-8205517

> JFR tool

## JDK-8205642

> Bump maximum recognized class file version to 56 for JDK 12

## JDK-8205647

> Add source 12 and target 12 to javac

## JDK-8205917

> IllegalArgumentException when MH would have too many parameters is not specified for several methods

## JDK-8206084

> Clarify that XMLStreamReader.next() throws NoSuchElementException when hasNext() is false

## JDK-8206877

> Remove javac support for 6/1.6 source and target values

6 / 1.6ソースおよびターゲット値のjavacサポートを削除。

## JDK-8206878

> Deprecate constructors of 7-era visitors

## JDK-8206982

> Compiler support for Raw String Literals (Preview)

Raw String Literals のプレビュー実装が承認されたが、Java 12では見送られた。

## JDK-8207181

> MethodHandleProxies.asInterfaceInstance does not support default methods

## JDK-8207241

> Compiler support for Switch Expressions (Preview)

switch式がプレビュー実装された。詳細は[[JEP 325|JEP#jep-325]]を参照。

## JDK-8207268

> Expire/remove the UseAppCDS option in JDK 12

## JDK-8207403

> Clarify the documentation of ProcessBuilder.startPipeline

## JDK-8207406

> Compiler Tree API support for Switch Expressions (Preview)

## JDK-8207768

> Improve exception messages during manifest parsing of jar archives

## JDK-8208071

> [Fmt-Ch] Implementation of ChoiceFormat math methods should delegate to java.lang.Math methods

## JDK-8208191

> package-info handling in RoundEnvironment.getElementsAnnotatedWith

## JDK-8208532

> -javafx mode should be on by default when JavaFX is available

## JDK-8208609

> Update --module-source-path to allow explicit source paths for specific modules

## JDK-8208689

> keytool importcert fails with CertificateParsingException if unknown certificate algorithms should be imported

## JDK-8208762

> Remove legacy sun.security.key.serial.interop property

## JDK-8209031

> SSLSocket should throw an exception when configuring DTLS

## JDK-8209317

> Deprecate serialVersionUID fields in interfaces

## JDK-8209318

> Disable all DES cipher suites

## JDK-8209524

> (enum) Serialized Form javadoc for java.lang.Enum is misleading

## JDK-8209685

> Create Collector which merges results of two other collectors

[サンプルコード](https://github.com/NishimotoSatoshi/StudyJava12/blob/master/src/jp/co/opst/s029817/study/java12/issue/Jdk8209685.java)

`Collectors::teeing` が追加された。
これを用いると、1つのストリームを、2つの異なるコレクターでそれぞれ集計し、
その結果を合わせることができる。

## JDK-8209857

> Obsolete error reporter

## JDK-8210210

> File Chooser Shortcut Panel folders under on JDK 9

## JDK-8210377

> CharsetDecoder/Encoder's constructor does not reject NaN

## JDK-8210522

> Improve filtering for classes with security sensitive fields

## JDK-8210556

> create --source --target synonyms for -source -target

## JDK-8210693

> The "com.sun.awt.SecurityWarning" class can be dropped

## JDK-8210801

> Provide a default native GSS-API library on Windows

## JDK-8210822

> Support dns_canonicalize_hostname in krb5.conf

## JDK-8210877

> source file mode for JVM should provide a hook to locate the source file

## JDK-8210893

> Deprecate TLABStats

## JDK-8210991

> Arrays.asList methods needs better documentation

## JDK-8211010

> Add exception handling methods to CompletionStage and CompletableFuture

## JDK-8211132

> Support {@systemProperty <name>} tag

## JDK-8211316

> DateTimeFormatterBuilder's appendInstant() method should parse any offset provided in the input

[サンプルコード](https://github.com/NishimotoSatoshi/StudyJava12/blob/master/src/jp/co/opst/s029817/study/java12/issue/Jdk8211316.java)

`DateTimeFormatter.ISO_INSTANT` が、
ISO-8601のオフセット指定 (ex. `"2019-08-15T14:20:30+09:00"`)をパースできなかった問題が解決された。

## JDK-8211739

> Square character support for the Japanese new era

## JDK-8211763

> Override javax.crypto.Cipher.toString()

## JDK-8211846

> A new switch to control verbosity of hs-err files

## JDK-8212050

> Remove Finalize methods from FileInputStream and FileOutputStream

## JDK-8212051

> KeyAgreement#generateSecret is not reset for ECDH based algorithm

## JDK-8212094

> (reflect) toGenericString fails to print bounds of type variables on generic methods

## JDK-8212111

> Deprecating the default keytool -keyalg value

## JDK-8212120

> Unicode 11.0.0

`java.lang.Character` にUnicode 11.0.0が適用された。

## JDK-8212188

> Copy Java XML Digital Signature API Specification into java.xml.crypto javadocs

## JDK-8212198

> Remove Finalize methods from ZipFile, Inflater and Deflater

## JDK-8212549

> [macos] support full window content options

## JDK-8212658

> CSR for Promptly Return Unused Committed Memory from G1

## JDK-8212823

> Disable anon and NULL cipher suites

## JDK-8212942

> Loosen the range of JapaneseEra

## JDK-8213022

> {@value} should be permitted in module documentation

## JDK-8213055

> Define Japanese new Era character

## JDK-8213161

> Add SSLSession accessors to HttpsURLConnection and SecureCacheResponse

## JDK-8213217

> Add protected constructor java.net.ServerSocket(SocketImpl)

## JDK-8213310

> Clarify runtime vs compile time annotations for RoundEnvironment.getElementsAnnotatedWith(Class)

## JDK-8213326

> (props) Properties.loadFromXML does not fully comply with the spec

## JDK-8213401

> Support choosing group name in keytool keypair generation

## JDK-8213493

> X25519 private key PKCS#8 encoding/decoding is incorrect

## JDK-8213551

> Initial value of user.timezone system property change

## JDK-8213577

> Update the default SSL session cache size to 20480

## JDK-8213696

> Make restricted headers in HTTP Client configurable and remove Date by default

## JDK-8213813

> Add the AllowArchivingWithJavaAgent diagnostic vm option to allow the use of the -javaagent option during CDS dumping

## JDK-8213889

> URLPermission with query or fragment behaves incorrectly

## JDK-8213915

> jdeps --print-module-deps should report missing dependences

## JDK-8214081

> Allocation of Old generation of Java Heap on alternate memory devices.

## JDK-8214270

> Relax DNSName restriction as per RFC 1123

## JDK-8214301

> Remove vestiges of gopher: protocol proxy properties

## JDK-8214322

> Change the mechanism by which JDK loads the platform-specific PrinterJob implementation

## JDK-8214349

> Implementation: JEP 189: Shenandoah: A Low-Pause-Time Garbage Collector (Experimental)

## JDK-8214443

> Remove TLS v1 and v1.1 from SSLContext required algorithms

## JDK-8214458

> Port ShenandoahTaskTerminator to mainline and make it default

## JDK-8214511

> Add "POSIX_SPAWN" as valid value to jdk.lang.Process.launchMechanism on Linux

## JDK-8214832

> Mark deprecated netscape.javascript.JSObject::getWindow API forRemoval=true

## JDK-8215025

> Object.hashCode should not mention anything about memory addresses

## JDK-8215049

> Provide a simple hexdump facility for binary data

バイナリーデータを16進ダンプ表示する為の `java.util.HexFormat` が実装される。
現在は Enhancement JDK-8170769: Provide a simple hexdump facility for binary data の待ちになっているが、
修正バージョンは tbd_major になっている。

## JDK-8215153

> String::transform spec clarification

## JDK-8215320

> Amend the Standard Algorithm Names specification to clarify that names can be defined in later versions

## JDK-8215490

> Remove String::align

JEP 326：Raw String Literals (preview) の廃止により、String::alignは不要になった。

## JDK-8215499

> String::indent inconsistency with blank lines

## JDK-8215649

> remove equals and hashCode implementations from j.l.i.VarHandle

## JDK-8215682

> Remove compiler support for Raw String Literals from JDK 12

Raw文字列リテラルはJDK 12からは廃止されるので、Javaコンパイラーに導入されたコードを削除する。
なお、廃止された根拠は、[JEP proposed to drop from JDK 12: 326: Raw String Literals (Preview)](http://mail.openjdk.java.net/pipermail/jdk-dev/2018-December/002402.html)を参照。

## JDK-8215719

> G1PeriodicGCSystemLoadThreshold should be a double

## JDK-8216177

> Clarify the singleton description in j.t.c.JapaneseEra class

## JDK-8216351

> Missing since information in deprecation of constructor visitors

## JDK-8216402

> Command-line help wrong for javac --module

## JDK-8217409

> rmic does not support classes compiled with the option --enable-preview

## JDK-8217938

> Support new Japanese era in java.lang.Character for Java SE 12

## JDK-8217939

> Clarify support for the new Japanese era in java.time.chrono.JapaneseEra

## JDK-8223456

> Delayed starting of debugging via jcmd
