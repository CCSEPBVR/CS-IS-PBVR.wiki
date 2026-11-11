# Communication
Communicationはサーバとの接続設定、可視化モード設定、サンプリング設定、各種パラメータファイル指定、チャットや共有機能を提供するパネル  
<p align="center">
    <img src="img/Communication/01.png" width="35%">
</p>

---

## 設定項目
### 接続
- **Address**
  - 接続先サーバのWebSocketアドレスを設定する  
  - 例 `ws://127.0.0.1:60000`
- **Connect**
  - サーバへ接続する
- **Disconnect**
  - サーバ接続を切断する
- **ID**
  - Settings Apply後に割り当てられたUser IDを表示する
- **Is Operator**
  - 操作権限の有無を表示する  
  - trueの場合は操作権限あり
---

### 可視化モード
- **Local Viz**
  - ローカル環境で可視化を行うモードを選択する
- **Remote Viz (Client/Server)**
  - 遠隔地PCのサーバと通信して可視化を行うクラサバモードを選択する
- **Remote Viz (In-Situ)**
  - In-Situ可視化を行うモードを選択する  
  - In-Situではボリュームデータや転送関数ファイル指定が不要になる
---

### サンプリング
- **Uniform**
  - Uniformサンプリングを選択する
- **Metropolis**
  - Metropolisサンプリングを選択する
- **Rejection**
  - Rejectionサンプリングを選択する
---

### ファイルパス
- **Volume Data File Path**
  - ボリュームデータファイルを指定する  
  - 対応拡張子は `.pfi` `.pfl`
- **Transfer Function File Path**
  - 転送関数ファイルを指定する  
  - 対応拡張子は `.json`
  - 旧形式の `.tfe` は、[旧形式のtfeファイルからの変換](TransferFunctionEditor_JP#旧形式のtfeファイルからの変換)を参照してJSONに変換してから指定する
- **Browse (Volume Data)**
  - ボリュームデータファイルを選択する
- **Browse (Transfer Function)**
  - 転送関数ファイルを選択する
- **Settings Apply**
  - 選択したモード、サンプリング、ファイルパスをサーバへ送信し設定を反映する
---

### 操作権限
- **Transfer Operator ID**
  - 操作権限を移譲したいUser IDを入力する
- **Transfer Operator Apply**
  - 指定したUser IDへ操作権限を移譲する  
  - 操作権限がない場合は実行できない
---

### チャット
- **Chat**
  - チャットメッセージを入力する  
  - Enterで送信する
- **Chat Log**
  - 受信したチャットや入退室メッセージを表示する
---

### 共有
<p align="center">
    <img src="img/Communication/02.png" width="35%">
</p>

- **Share View**
  - 現在の視点(ビュー)を他ユーザへ共有する
- **Share List**
  - 共有されたビューの一覧を表示する  
  - ダブルクリックでそのビューへ移動する
