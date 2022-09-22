# as-playground の構造

## 基本 (ブックマークレット版)
基本的には、イベント名、コメントデータ、現在の再生位置 (コメントデータのタイミングを合わせるため) のみ取得しています。

```mermaid
flowchart TB;

subgraph Host["Host (PC or タブレットなど) のブラウザ"]
  subgraph As["AS*BI STAGE を開いているタブ"]
    AsPage["AS*BI STAGE"]
    AsBridge
    
    subgraph HostAngularApp["Iframe (Angular App)"]
      HostComponent
    end
  end
  
  Bookmarklet["ブックマークレット"]
  
end

subgraph AsServer["AS*BI STAGE のサーバ"]
  AsCommentServer["コメントサーバ"]
end

Bookmarklet--"AsBridge を<br>ページ内に注入"-->AsBridge
AsPage<--"DOM"-->AsBridge

AsBridge--"postMessage (コメントデータ)"-->HostComponent
HostComponent--"postMessage (制御)"-->AsBridge

AsCommentServer--"WebSocket (コメントデータ)"-->AsPage

subgraph Viewer["Viewer (本人のスマートフォン等) のブラウザ"]
  subgraph ViewerAngularApp["Angular App"]
    ViewerComponent
  end
end

HostComponent--"WebRTC (コメントデータ)"-->ViewerComponent
```

## Chrome拡張機能版
ブックマークレット版の取得内容に加え、連携したスマートフォン (Viewer) からコメントを投稿するための情報を読み書きしています。

```mermaid
flowchart TB;

subgraph AsServer["AS*BI STAGE のサーバ"]
  AsCommentServer["コメントサーバ"]
end

subgraph Host["Host (PC or タブレットなど) のブラウザ"]
  subgraph As["AS*BI STAGE のページ"]
    AsPage["AS*BI STAGE"]
    AsBridge
    WebSocketHook
    
    subgraph HostAngularApp["Iframe (Angular App)"]
      HostComponent
    end
  end
  
  subgraph ChromeExtension["Chrome拡張機能"]
    ContentScript["ContentScript"]
  end
  
end

ChromeExtension--"AsBridge を<br>ページ内に注入"-->AsBridge
ChromeExtension--"WebSocketHook を<br>ページ内に注入"-->WebSocketHook
AsPage<--"DOM"-->AsBridge

AsCommentServer<--"WebSocket (コメントデータ)"-->WebSocketHook<--"WebSocket (コメントデータ)"-->AsPage

AsBridge--"postMessage (コメントデータ)"-->HostComponent
HostComponent--"postMessage (制御)"-->AsBridge

subgraph Viewer["Viewer (本人のスマートフォン等) のブラウザ"]
  subgraph ViewerAngularApp["Angular App"]
    ViewerComponent
  end
end

HostComponent--"WebRTC (コメントデータ)"-->ViewerComponent
```

