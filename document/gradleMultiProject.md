---
# Gradleマルチプロジェクト構成について

[TOPに戻る](../README.md)

【作り方】

- 親プロジェクトのフォルダを用意する。
- 子プロジェクトのフォルダを用意する。
    - SpringBootのプロジェクトを移植する場合は、そのプロジェクトをそのまま配置してよい。
    - 新規に枠だけ作る場合は、空プロジェクトでもよい。
- 親プロジェクトのフォルダに「settings.gradle」を用意し、次のように記述する。

```settings.gradle
rootProject.name = "[親プロジェクト名(＝親プロジェクトのフォルダ名)]"

include("[子プロジェクト名]")
include("[子プロジェクト名]")
...

＜例＞
rootProject.name = "freedom"

include("freedom-remainz")
include("freedom-frontier")
include("freedom-mechanism")

【重要！】
子プロジェクト間に親、子、孫の関係がある場合も、最上位の親プロジェクトでは一律横並びのincludeでよい。
子プロジェクト間の関係性は、各プロジェクトで別途、設定する。
```

- 親プロジェクトに「build.gradle」を配置し、次のような全プロジェクト共通設定を記述する。

```build.gradle
// プラグイン設定
plugins {

    // Javaを使用するための設定
    id 'java'
}

// 全プロジェクト横断設定
allprojects {

    // グループ及びバージョンの設定
    group = 'com.freedom'
    version = '1.0.0'

    // リポジトリの設定
    repositories {
        mavenCentral()
    }
}

// サブプロジェクトの設定
subprojects {

    // Javaを使用するための設定
    apply plugin: 'java'

    // Javaの設定
    java {
        toolchain {
            languageVersion = JavaLanguageVersion.of(21)
        }
    }

    // テストの設定
    test {

        // JUnitプラットロームを使用する
        useJUnitPlatform()
    }
}

【重要！】
子プロジェクトの「build.gradle」で親と異なる設定を記述した場合は、子の設定が優先される。
```

- 各子プロジェクトに「build.gradle」を配置する。
    - SpringBoot移植ならそのまま、空フォルダでも次のような最小限の記載は入れておく。

```build.gradle
【将来共通ライブラリにする空フォルダの記述例】
// プラグイン設定
plugins {

    // 本プロジェクトをJavaライブラリとするための設定
    id 'java-library'
}

// グループ及びバージョンの設定
group = 'com.freedom'
version = '0.0.1-SNAPSHOT'

// Javaの設定
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

// 依存関係の設定
dependencies {
}
```

- 子プロジェクト間で更に親子関係を付ける場合、「build.gradle」に子としたいプロジェクトを次のように記述する。

```
【この例は「freedom-frontier」が「freedom-remainz」を子プロジェクトとする設定】
// 依存関係の設定
dependencies {

    // 共通ライブラリを使用するための設定
    implementation project(":freedom-remainz")
```

- 一通り設定ファイルが記述できたら、親プロジェクトでGradleビルドコマンドが実行できることを確認する。

```cmd
【Windowsの場合】
cd [build.gradleがあるパス]
chcp 65001
set JAVA_HOME=[Javaインストールディレクトリ]
set JAVA_OPTS=-Dfile.encoding=UTF-8
gradlew clean
gradlew build

＜例＞
cd C:\10_local\60_github\freedom
chcp 65001
set JAVA_HOME=C:\pleiades\2024-12\java\21
set JAVA_OPTS=-Dfile.encoding=UTF-8
gradlew clean
gradlew build
```

