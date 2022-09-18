# 開発の初め方

※アソビステージの規約に抵触する行為は一切行いません。もし万が一、そのような Pull Request を提出いただいても、拒否をいたします。

## 0. ソフトウェアのインストール

* Git
* Google Chrome
* Node.js 16+
* Visual Studio Code

## 1. SkyWay のアプリケーション登録

Skyway Community Edition (無料版) でアカウント登録し、アプリケーション登録を行ってください。

## 2. ソースコードの取得

```
$ git clone git@github.com:arisucool/as-playground.git

$ npm install
```

## 3. 環境設定ファイルの編集

環境設定ファイルを開き、SkyWay の API キーを記述してください。
(SkyWay の開発者登録は、 https://webrtc.ecl.ntt.com/ から無料で行えます。)

`src/environments/environment.ts`:

```
export const environment = {
  production: false,
  skyWayApiKey: '********************************'
};
```

`src/environments/environment.prod.ts`:

```
export const environment = {
  production: true,
  skyWayApiKey: '********************************'
};
```

## 4. サーバの起動

以下のようにコマンドを実行してください。

```
$ npm run dev
```

開発用サーバが起動しますので、Web ブラウザで https://localhost:4200/ を開いてください。
