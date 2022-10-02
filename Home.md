# Kubera
## Kubera(仮名) とは
「クベーラ」と読みます。E2Eテストの自動化を簡単に作成、実施できるようにするための自動化サポートツールです。  
決められたルールに従って作成されたテストケース(Excelファイルなど)を読み込んで、そのままテストを実行することができます。  

画面の操作は、Selenium,Selenideを利用しています。 JUnit ベースで実行されるので、CIツールと相性が良いです。

操作対象のオブジェクトを特定するためにある程度の`Seleniumでの特定ルール`(CSSセレクタなどの知識)が必要となります。

### Excelテストケース
基本的な操作方法(下図のC～F列)をまとめて定義しておき、その定義に対してテストケースごとに操作の要否や実値を設定することで、同じようなテストケースのパターンを一覧で形式で管理できます。  
![image](https://user-images.githubusercontent.com/109008206/193456662-49a52cbf-7673-4bcc-b992-c1275349cca0.png)
実ファイルは[こちら](https://github.com/kubera-test/kubera/blob/main/kubera/src/test/resources/excel/kubera-template.xlsx)

### JSONテストケース
テストケースを一つずつJSON形式で記載して管理できます。  
![image](https://user-images.githubusercontent.com/109008206/193458094-a578e218-2f04-44f2-972a-2e4d8577d5f6.png)
実ファイルは[こちら](https://github.com/kubera-test/kubera/blob/main/kubera/src/test/resources/json/kubera-template.json)  

機能として用意はされていますが可読性が高いわけでもないので、この形式での管理はお勧めしません。  
別途準備されているドキュメントからJSONファイルを生成するツールや、テストケースを入力するUIを独自で作成していただくためのインターフェースとしての利用を想定しています。
## 環境準備
**準備中**
## 使い方(Excelテストケース)
### 画面操作候補一覧の作成ツール
**準備中**
### テストケースの作成
**準備中**
### テストケースのカスタマイズ
**準備中**
## テストケースフォーマットの自作方法
**準備中**
