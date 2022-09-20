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

## 3. ソースコードの取得 ・ 依存モジュールのインストール

ホームディレクトリなどでターミナルを開き、以下のコマンドを実行してください。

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

## 5. ビルド ・ 開発用サーバの起動

以下のようにコマンドを実行してください。このコマンドにより、ビルドが実行され、開発用サーバが起動します。

```
$ npm run dev
```


以下のように表示されれば、準備完了です。
```
** Angular Live Development Server is listening on 0.0.0.0:4200, open your browser on https://localhost:4200/ **


✔ Compiled successfully.
```


続けて、Web ブラウザで https://localhost:4200/ を開いてください。

## 6. 開発に際して

### 全般

* ご質問・ご相談:　Twitter の [@arisucool](https://twitter.com/arisucool) へDMをお送りいただけますと幸いです。
* 不具合報告:　GitHub の [Issues](https://github.com/arisucool/as-playground/issues) へご投稿いただけますと幸いです。

### 開発者向け トラブルシューティング

#### エラー `https://localhost:4200/host... のウェブページは一時的に停止しているか、新しいウェブアドレスに移動した可能性があります。`

まず、開発中サーバ (`npm run dev` コマンド)が実行中であることをご確認ください。

次に、Google Chrome で https://localhost:4200/ を開いて、「この接続ではプライバシーが保護されません」のようなエラーが表示されないことを確認してください。
もしこのようなエラーが表示された場合は、エラー画面の下部にある [詳細設定] ボタンをクリックし、 [localhost にアクセスする（安全ではありません）] をクリックしてください。

※ as-playground の開発用サーバは、HTTPS (暗号化通信) でサーブする必要がありますが、この場合、正規の証明書ではなく、開発用の自己署名証明書を使用することになるため、ブラウザは」証明書エラーを表示します。このような挙動は、HTTPS を使用した開発時において、一般的です。