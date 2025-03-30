# 🌐 Metro フレームワークを使った SOAP Webサービス サンプル (Tomcat10, Maven)

## 📌 概要

Metro フレームワークを使用して、Tomcat 10 上で動作するシンプルな SOAP Web サービスを構築するサンプルです。

- サーバーサイドで SOAP Web サービスを提供する。
- クライアント側からリクエストを送信して、レスポンスを受け取る。
- WAR ファイルを作成し、Tomcat 10 にデプロイする。

---

## 1. pom.xml の設定 (全体)

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>example</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>

    <dependencies>
        <!-- Metro ライブラリ (Jakarta EE 9 対応) -->
        <dependency>
            <groupId>com.sun.xml.ws</groupId>
            <artifactId>jaxws-ri</artifactId>
            <version>3.0.0</version>
        </dependency>

        <!-- Jakarta Servlet API -->
        <dependency>
            <groupId>jakarta.servlet</groupId>
            <artifactId>jakarta.servlet-api</artifactId>
            <version>5.0.0</version>
            <scope>provided</scope>
        </dependency>

        <!-- JAX-WS API -->
        <dependency>
            <groupId>jakarta.xml.ws</groupId>
            <artifactId>jakarta.xml.ws-api</artifactId>
            <version>3.0.0</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>11</source>
                    <target>11</target>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-war-plugin</artifactId>
                <version>3.3.1</version>
            </plugin>
        </plugins>
    </build>

</project>
```

---

## 🔍 注意点

Metro の `jaxws-ri` バージョン **3.0.0** は Jakarta EE 9+ (Tomcat 10) に対応しています。

Tomcat 10 は Jakarta EE 9 に準拠しており、パッケージ名が `javax.*` から `jakarta.*` に変更されています。Metro 3.0.0 はこれに対応しているため、Tomcat 10 環境で動作可能です。

### ✅ 対応方法

1. **pom.xml で ************************************************`jaxws-ri`************************************************ のバージョンを ************************************************`3.0.0`************************************************ に設定する。**
2. **Jakarta EE 9 対応の API (********`jakarta.xml.ws-api`********\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* など) を利用する。**

---
