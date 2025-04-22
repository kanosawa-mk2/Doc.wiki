Eclipse Metro WSIT 4.0.0 ユーザーガイド要約
1. はじめに
1.1 必要なソフトウェア
Metroを使用するには、Java SE 11以降が必要です。​
projects.eclipse.org
+1
GitHub
+1

1.2 WSITとは
WSIT（Web Services Interoperability Technologies）は、Javaと他のプラットフォーム（例：.NET）間の相互運用性を提供するための拡張機能です。​
mvnrepository.com
+4
projects.eclipse.org
+4
mvnrepository.com
+4

1.2.1 ブートストラップと構成
サービスの起動と設定方法について説明します。​

1.2.2 メッセージ最適化技術
Fast Infosetなどの技術を使用して、メッセージの効率を向上させます。​
[mvnrepository.com](https://mvnrepository.com/artifact/org.glassfish.metro/wsit-impl/4.0.0?utm_source=chatgpt.com)

1.2.3 信頼性の高いメッセージング技術
WS-ReliableMessagingを使用して、メッセージの確実な配信を保証します。​

1.2.4 セキュリティ技術
WS-Securityなどの標準を使用して、メッセージのセキュリティを確保します。​

1.3 Metroと.NET WCFの関係
Metroは、.NETのWindows Communication Foundation（WCF）と互換性があり、異なるプラットフォーム間でのサービスの相互運用性を実現します。​

1.4 Metroの仕様
Metroは、以下のJakarta EE仕様に準拠しています：​
projects.eclipse.org
+2
projects.eclipse.org
+2
projects.eclipse.org
+2

Jakarta XML Web Services 4.0

Jakarta SOAP with Attachments 3.0

Jakarta XML Binding 4.0

Jakarta Activation 2.1​
projects.eclipse.org
+2
projects.eclipse.org
+2
projects.eclipse.org
+2
projects.eclipse.org
+1
projects.eclipse.org
+1

1.5 Metro技術の動作原理
各技術（メッセージ最適化、信頼性の高いメッセージング、セキュリティ）の内部動作について説明します。​

2. Metroの使用方法
2.1 Metroツール
開発に役立つツールの紹介と使用方法を説明します。​

2.2 Mavenを使用したMetroの利用
Mavenプロジェクトおよび非MavenプロジェクトでのMetroの統合方法を説明します。​

2.3 NetBeansでの開発
NetBeans IDEを使用したMetro Webサービスの開発手順を説明します。​

2.4 Eclipseでの開発
Eclipse IDEを使用したMetro Webサービスの開発手順を説明します。​

2.5 ロギング
SOAPメッセージのロギング方法と、クライアントおよびサーバー側での設定方法を説明します。​

2.6 Metroエンドポイントのデプロイ
WARファイルの内容や、sun-jaxws.xmlの使用方法について説明します。​
[Eclipse Metrics](https://metrics.eclipse.org/projects/ee4j.metro/?utm_source=chatgpt.com)

2.7 ハンドラーとMessageContext
効率的なハンドラーの実装方法と、MessageContextの使用方法を説明します。​

2.8 WebLogic 12でのMetroのデプロイ
WebLogic 12でのMetroのデプロイ手順を説明します。​

2.9 ローカルにパッケージされたWSDLを使用したクライアントアプリケーションの開発
ローカルWSDLを使用したクライアントの開発方法を説明します。​

2.10 WSDL内のエンドポイントアドレスの上書き
BindingProvider.ENDPOINT_ADDRESS_PROPERTYの使用方法など、エンドポイントアドレスの上書き方法を説明します。​

2.11 Webサービスでの状態の維持
セッション管理や状態の維持方法を説明します。​

2.12 FastInfosetの使用
FastInfosetを使用したメッセージの最適化方法を説明します。​
[mvnrepository.com](https://mvnrepository.com/artifact/org.glassfish.metro/wsit-impl/4.0.0?utm_source=chatgpt.com)

2.13 Metroの高可用性サポート
Metroでの高可用性の実現方法を説明します。​
[Eclipse Metrics](https://metrics.eclipse.org/projects/ee4j.metro/?utm_source=chatgpt.com)

3. WSDLのコンパイル
3.1 共通スキーマを共有する複数のWSDLのコンパイル
共通スキーマを使用する複数のWSDLのコンパイル方法を説明します。​

3.2 参照されていないスキーマの処理
参照されていないスキーマの処理方法を説明します。​

3.3 XMLスキーマバインディングのカスタマイズ
XMLスキーマバインディングのカスタマイズ方法を説明します。