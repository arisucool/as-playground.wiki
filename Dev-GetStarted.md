# 開発の初め方

## 0. お約束

***本プロジェクトは、あくまで健全な範囲で、アソビステージの利便性を向上することを目的としています。
従って、規約に抵触する違法行為や、運営様のご迷惑となる行為は一切行いません。***

もし万が一、そのような Pull Request を提出いただいても、拒否をいたします。可否の判断はプロジェクト管理者が行います。あらかじめ、ご了承ください。

## 1. ソフトウェアのインストール

* Git
* Google Chrome
* Node.js 16+
* Visual Studio Code

## 2. SkyWay のアプリケーション登録

Skyway Community Edition (無料版) のアカウントを登録し、アプリケーション登録を行ってください。

## 3. ソースコードの取得

```
$ git clone git@github.com:arisucool/as-playground.git

$ npm install
```

## 4. 環境設定ファイルの編集

以下の環境設定ファイルを開き、SkyWay の API キーを記述してください。

`src/environments/environment.ts`:

```ts
export const environment = {
  production: false,
  skyWayApiKey: '********************************'
};
```

`src/environments/environment.prod.ts`:

```ts
export const environment = {
  production: true,
  skyWayApiKey: '********************************'
};
```

## 5. サーバの起動

以下のようにコマンドを実行してください。

```
$ npm run dev
```

開発用サーバが起動しますので、Web ブラウザで https://localhost:4200/ を開いてください。

## 6. 開発に際して

* ご質問・ご相談:　Twitter の [@arisucool](https://twitter.com/arisucool) へDMをお送りいただけますと幸いです。
* 不具合報告:　GitHub の [Issues](https://github.com/arisucool/as-playground/issues) へご投稿いただけますと幸いです。