# Mavenのアーキタイプとは？

Mavenのアーキタイプ（archetype）は、新しいプロジェクトを作成する際の**「テンプレート」**のことです。Mavenプロジェクトを素早くセットアップするために、事前に定義されたディレクトリ構成、設定ファイル（`pom.xml` など）、およびサンプルコードを提供してくれます。

## 🔍 Mavenアーキタイプとは？
アーキタイプは、Mavenで新しいプロジェクトを生成するための雛形です。例えば、Webアプリ用のアーキタイプを選択すると、標準的なディレクトリ構造や`web.xml`ファイルなどの設定が自動で生成されます。

- **`src/main/java`**：Javaソースコード用ディレクトリ  
- **`src/main/resources`**：リソースファイル用ディレクトリ  
- **`src/main/webapp`**：Webアプリケーションの静的ファイルや`WEB-INF`ディレクトリを配置する場所  
- **`pom.xml`**：Mavenプロジェクトの設定ファイル  

---

## 🌟 よく使われるWebアプリ系のアーキタイプ
Webアプリを作成する際に一般的に使用されるアーキタイプはいくつかあります。

### 1. `maven-archetype-webapp`（標準的なWebアプリ用）
最もシンプルなWebアプリの雛形。静的HTMLやJSPを使ったサーブレットベースのアプリに向いています。

```bash
mvn archetype:generate -DgroupId=com.example -DartifactId=my-webapp -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false
```

- 特徴：非常にシンプル。src/main/webapp/WEB-INF/web.xml が生成される。
- 使用例：小規模なServlet/JSPアプリケーション。

### 2. org.apache.struts:struts2-archetype-starter（Struts2ベースのWebアプリ）
MVCフレームワークであるStruts2を使ったWebアプリケーションのテンプレート。

```bash
mvn archetype:generate -DgroupId=com.example -DartifactId=my-struts2-app -DarchetypeGroupId=org.apache.struts -DarchetypeArtifactId=struts2-archetype-starter -DinteractiveMode=false
```

- 特徴：Struts2特有の設定が自動生成される。
- 使用例：MVCパターンを意識したJava Webアプリ。

### 3. org.springframework.boot:spring-boot-archetype（Spring BootベースのWebアプリ）
Spring Bootを利用したWebアプリケーション用のアーキタイプ。

```bash
mvn archetype:generate -DgroupId=com.example -DartifactId=my-spring-boot-app -DarchetypeGroupId=org.springframework.boot -DarchetypeArtifactId=spring-boot-archetype -DinteractiveMode=false
```

- 特徴：application.properties や Spring Bootの設定ファイルが自動生成される。
- 使用例：モダンなマイクロサービスベースのWebアプリケーション。




