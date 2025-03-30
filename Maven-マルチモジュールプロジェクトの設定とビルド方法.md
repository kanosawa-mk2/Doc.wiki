# Maven マルチモジュールプロジェクトの設定とビルド方法

Mavenを使ってマルチモジュールプロジェクトを構成し、ビルドする方法について説明します。

---

## 🌳 マルチモジュール構成の例

```
parent-project/            <- 親プロジェクト (共通設定を一元管理)
│
├── pom.xml                <- 全体設定 (dependencies, Java version などを管理)
│
├── common/                <- 共通処理プロジェクト
│   └── pom.xml
│
├── batch1/                <- バッチ実行用プロジェクト1
│   └── pom.xml
│
├── batch2/                <- バッチ実行用プロジェクト2
│   └── pom.xml
│
└── test-common/           <- テスト用共通処理プロジェクト
    └── pom.xml
```
---
### 📌 親プロジェクト (parent-project/pom.xml)
```
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>parent-project</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>common</module>
        <module>batch1</module>
        <module>batch2</module>
        <module>test-common</module>
    </modules>

    <properties>
        <java.version>11</java.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter</artifactId>
                <version>2.5.4</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>${java.version}</source>
                    <target>${java.version}</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```
### 📌 共通処理プロジェクト (common/pom.xml)
```
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>parent-project</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <artifactId>common</artifactId>
</project>
```
### 📌 バッチ実行用プロジェクト (batch1/pom.xml, batch2/pom.xml)
```
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>parent-project</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <artifactId>batch1</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
    </dependencies>
</project>
```
### 📌 テスト用共通処理プロジェクト (test-common/pom.xml)
```
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>parent-project</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <artifactId>test-common</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
    </dependencies>
</project>
```
---
## 📂 **テスト用共通処理の管理**
テスト用共通処理は、**`test-common`** モジュールで管理するのが一般的です。このモジュールには、テストデータの作成、モックオブジェクト、テストヘルパーなど、他のテストモジュールで共通して使用されるロジックを集めます。

具体的な例として、以下のように構成します。

### 1. **`test-common` モジュール**
- **`test-common`** モジュールには、JUnitのヘルパークラスや、テスト用のデータセット作成ロジック、Mockサーバーのセットアップなどを含めます。
- このモジュールは、他のモジュールのテストで共通して使える処理やデータ生成を提供します。

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>parent-project</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <artifactId>test-common</artifactId>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-api</artifactId>
            <version>5.7.0</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.mockito</groupId>
            <artifactId>mockito-core</artifactId>
            <version>3.6.0</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

### **`test-common` モジュールの実装例**

```java
// Example of a helper class in test-common module
public class TestHelper {
    public static String generateMockData() {
        return "Test Data";
    }
}
```

## 📂 **実際のテストケースの管理**
テストケースは各バッチモジュール（`batch1`, `batch2`など）の中に記述しますが、**`test-common`** モジュールで作成した共通のテスト処理を活用してテストを実行します。

### 2. **バッチモジュールのテスト (`batch1`, `batch2`)**
- 各バッチプロジェクトの `src/test/java` 以下でテストを記述します。
- 必要に応じて、`test-common` モジュールのクラスやデータを参照してテストを行います。

#### `batch1` モジュールのテスト例

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;
import com.example.testcommon.TestHelper;

public class Batch1Test {

    @Test
    public void testBatch1Functionality() {
        String data = TestHelper.generateMockData();
        assertEquals("Test Data", data);
    }
}
```

### 3. **依存関係の管理**
- バッチモジュールのテストコードは、`test-common` モジュールを依存関係として追加します。
- 親 `pom.xml` にも `test-common` を依存関係として管理します。

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>test-common</artifactId>
    <version>1.0-SNAPSHOT</version>
    <scope>test</scope>
</dependency>
```

## 🌟 **構成例まとめ**

```
parent-project/
├── pom.xml                <- 共通設定 (依存関係やビルド設定)
├── common/                <- 共通処理モジュール
│   └── pom.xml
├── batch1/                <- バッチ実行用プロジェクト1
│   └── pom.xml
│   └── src/test/java
│       └── Batch1Test.java
├── batch2/                <- バッチ実行用プロジェクト2
│   └── pom.xml
│   └── src/test/java
│       └── Batch2Test.java
└── test-common/           <- テスト用共通処理モジュール
    └── pom.xml
    └── src/main/java
        └── TestHelper.java
```

## 🌟 **ポイント**
- **`test-common` モジュール**は、テスト用の共通処理を一元管理し、他のモジュールから再利用可能。
- 各バッチモジュール内では、**`test-common` モジュールを依存関係として追加**して、共通のテスト処理を活用します。
- テストケースは**バッチモジュール内で記述**し、テスト共通処理をインポートしてテストを簡潔にします。


---

## 📌 Mavenビルド方法

### 1. **クリーンビルド (全プロジェクトを再ビルドする)**
```sh
mvn clean install
```
- `clean`: `target` ディレクトリを削除し、クリーンな状態でビルドを開始。
- `install`: 各モジュールをビルドして、ローカルリポジトリ (`~/.m2/repository/`) にインストール。

### 2. **特定のモジュールをビルドする**
```sh
mvn clean install -pl batch1
```
- `-pl` (project list): 特定のモジュールを指定してビルドする。

### 3. **依存関係を含めてビルドする**
```sh
mvn clean install -pl batch1 -am
```
- `-am` (also make): 指定したモジュールが依存する他のモジュールも一緒にビルドする。

### 4. **プロファイルを利用したビルド**
開発環境や本番環境に応じた設定を行うことも可能です。例:

```sh
mvn clean install -P production
```
### 5. **ビルド成果物の確認**
ビルドが成功すると、各モジュールの `target` ディレクトリに成果物 (`.jar` ファイルなど) が生成されます。

- `common/target/common-1.0-SNAPSHOT.jar`
- `batch1/target/batch1-1.0-SNAPSHOT.jar`
- `batch2/target/batch2-1.0-SNAPSHOT.jar`
- `test-common/target/test-common-1.0-SNAPSHOT.jar`

## 🌟 ポイント
- `parent-project` の `pom.xml` で **依存関係やビルド設定を一元管理** できます。
- マルチモジュールプロジェクトを利用することで、新しいバッチプロジェクトを追加するのも簡単です。
- ビルドコマンドに `-pl` オプションを付けることで、**特定のプロジェクトのみビルド** することもできます。

---

## 🚀 実際にプロジェクトを作成してビルドする手順

以下の手順に従って、Maven マルチモジュールプロジェクトを作成し、ビルドを行います。

### 1. プロジェクトのディレクトリを作成
```sh
mkdir parent-project
cd parent-project
```

### 2. 親プロジェクトの `pom.xml` を作成
- 上記の「親プロジェクト (parent-project/pom.xml)」の内容をファイルとして保存。

### 3. モジュールディレクトリを作成
```sh
mkdir common batch1 batch2 test-common
```

### 4. 各モジュールの `pom.xml` を作成
- `common/pom.xml`, `batch1/pom.xml`, `batch2/pom.xml`, `test-common/pom.xml` をそれぞれ作成し、上記で示した内容をコピー。

### 5. ビルドの実行
```sh
mvn clean install
```

### 6. 成功を確認
各 `target/` フォルダに `.jar` ファイルが生成されていることを確認してください。

