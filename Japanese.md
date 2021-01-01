### ダウンロード  
[https://github.com/hss241/TransThunder/releases/download/v3.3.0/TransThunder.exe](https://github.com/hss241/TransThunder/releases/download/v3.3.0/TransThunder.exe)

### 使い方(日本語)
1. TransThunder.exeを起動する
2. 同階層に生成されるtransthunder.iniのlangに、翻訳先の言語を書く(他言語を日本語に翻訳するならenをjaに変える)
3. 翻訳先言語を変更したら、再起動する
4. 戦闘中のチャットが翻訳されてコンソールに出てくる！

---
### 翻訳の有無にかかわらず、チャットを受信した時にビープ音を鳴らす
1. transthunder.iniのbeepをTrueに書き換える

### 翻訳結果をブラウザで表示できます(スマホでも可能)
1. transthunder.iniのbrowseをTrueに書き換える
2. transthunder.iniのflaskとwebsocketにポート番号を書く(大抵書き換えなくても問題はない)
3. transthunder.iniのhostにIPアドレスを書く(このIPアドレスに対するアクセスだけ許可)
4. このソフトを起動しているPCのIPアドレスとポート番号をブラウザに入力
    例)http://localhost:10101/
5. コンソールと同じように表示される！

### DeepLを用いた翻訳を行う
- transthunder.iniでdeeplをTrueに設定すると、DeepLを用いた翻訳になります
  - Firefox(79.0)またはChrome(84.0.4147.30)以上のバージョンをインストールする必要があります
    - Firefoxが優先されます
    - サポートされていない言語は以前と同じように翻訳されます

### 翻訳されるもの
- 他の言語

### 翻訳されないもの
- 翻訳先と同じ言語