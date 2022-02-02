## Cloud9でランタイム「Python3.6」を選択してLambda関数を作成する際、エラーで失敗する
Cloud9にインストールされているpythonが3.7であったため、python3.6にダウングレードしてみましたがエラーは解消されませんでした。
解消方法が分かり次第追記しますが、一旦、回避策を記載しておきます。<br>
現状、Cloud9上からLambda関数を作成する場合のランタイムで選択可能なPythonは3.6しかありません。
 
【エラーメッセージ】<br>
    Title:Error creating serverless application<br>
    ErrorMessage:The following error was encountered when attempting to create your serverless application<br>
    Command failed: virtualenv venv -p python3.6<br />

【環境情報】<br>
　Python 3.7<br>
　OS:Amazon Linux 2<br>
    
【回避策】<br>
    OSは「Amazon Linux 2」以外を選択して、Cloud9を作成する。<br>
    下記OSでランタイム「Python3.6」のLambda関数が作成できることを確認済み。<br>
    Amazon Linux AMI※<br>
    ※Amazon Linux AMIは2020年12月31日をもって標準サポートを終了。