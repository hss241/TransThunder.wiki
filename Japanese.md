### 使い方(日本語)
1. TransThunder.exeを起動する
2. 同階層に生成されるtransthunder.iniのlangに、翻訳先の言語を書く(他言語を日本語に翻訳するならenをjaに変える)
3. 翻訳先言語を変更したら、再起動する
4. 戦闘中のチャットが翻訳されてコンソールに出てくる！

---
### チャットを受信した時にビープ音を鳴らす
1. transthunder.iniのbeepをTrueに書き換える

### 翻訳結果をブラウザで表示できます(スマホでも可能)
1. transthunder.iniのbrowseをTrueに書き換える
2. このソフトを起動しているPCのIPアドレスとポート番号をブラウザに入力
    例)http://localhost:10101/

### DeepLを用いた翻訳を行う
- transthunder.iniでdeeplをTrueに設定すると、DeepLを用いた翻訳になります
  - Firefox(100.0.2)、Chrome(101.0.4951.67)またはEdge(101.0.1210.53)以上のバージョンをインストールする必要があります
    - Firefox、Chrome、Edgeの順に優先されます
    - ブラウザの言語を用いて翻訳します