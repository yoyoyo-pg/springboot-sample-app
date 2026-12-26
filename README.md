# Spring Boot Sample Application

Spring Boot 3.1.5 と Java 17 を使用した、Thymeleaf で `Hello World!` を表示するサンプルアプリケーションです。

## 概要

- Spring Boot / Spring MVC
- Thymeleaf
- Gradle
- Docker
- AWS CDK によるインフラ構成

## 必要なもの

- Java 17
- Gradle 8.5
- Docker（コンテナとして実行する場合）
- Node.js と npm（CDK を使用する場合）

## ローカルでの実行

リポジトリのルートで Gradle を実行します。

```bash
gradle bootRun
```

起動後、ブラウザで http://localhost:8080/hello を開いてください。

テストとビルドは次のコマンドです。

```bash
gradle test
gradle build
```

## エンドポイント

| メソッド | パス | 概要 |
| --- | --- | --- |
| `GET` | `/hello` | Thymeleaf テンプレートに `Hello World!` を表示します |

## プロジェクト構成

```text
src/
├── main/
│   ├── java/com/example/
│   │   ├── SpringbootSampleAppApplication.java
│   │   └── HelloController.java
│   └── resources/
│       ├── application.properties
│       └── templates/hello.html
build.gradle
Dockerfile
buildspec.yml
infra/
```

テストクラスは現在リポジトリに含まれていません。

## Docker

Docker イメージをビルドして起動します。

```bash
docker build -t springboot-sample-app .
docker run --rm -p 8080:8080 springboot-sample-app
```

アクセス先は http://localhost:8080/hello です。

Docker のビルドステージでは Gradle を使用して JAR を作成し、ランタイムには Amazon Corretto 17 を使用します。

## AWS 構成

`infra/` は AWS CDK の TypeScript プロジェクトです。スタックをデプロイすると、次のリソースを作成できます。

- Amazon ECR リポジトリ `springboot-sample-app`
- AWS App Runner サービス
- Amazon CodeBuild プロジェクト
- Amazon CodePipeline

### CDK のセットアップ

```bash
cd infra
npm install
npm run build
npx cdk deploy InfraStack
```

AWS CLI の認証情報と、CDK がデプロイ先リージョンにアクセスできる権限が必要です。

CodePipeline の GitHub ソースには、AWS Secrets Manager の `github-token` シークレットから OAuth トークンを取得します。このシークレットを事前に作成し、`infra/lib/infra-stack.ts` のリポジトリ設定と一致させてください。

スタック削除時は ECR リポジトリも削除されます。

## 設定

サーバーポートなどは `src/main/resources/application.properties` で設定できます。例:

```properties
server.port=8081
```
