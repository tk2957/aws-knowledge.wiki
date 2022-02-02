## AmplifyコンソールでCodeCommitからホスティングする際、ビルドに失敗する
【エラーメッセージ】<br>
　The operation completed, but an error occurred. <br>
　A specific commit ID is not a valid Git object ID. <br>
　The specified ID was: HEAD.<br>
　Make sure that your request includes only valid commit IDs, and then try again.<br>
 
【環境情報】<br>
　リポジトリ：CodeCommit<br>
 
【原因】<br>
　作成時に作成されるロールにアタッチされたポリシーが適切でないため、リポジトリ(CodeCommit)へアクセスできず、ビルドに失敗する。<br>
　※以前、Amplifyを使用した人が作ったロールがそのまま残っていたのとAmplify用のロールはアカウントIDにつき１つだけなのが原因っぽい。。<br>
　＜具体例＞<br>
　（誤り）<br>
 　"Resource": [
                　"arn:aws:codecommit:ap-northeast-2:695370840371:eva"<br>            //リージョンIDとリソースIDが間違っている。<br>
　（正）  <br>
　"Resource": [
               　 "arn:aws:codecommit:us-east-2:695370840371:wildrydes-site"<br>        //CodeCommitの画面からリソースIDは確認できます<br>
                
【対応】<br>
　既存のAmplify用のロールを削除し、Amplifyコンソールから「ウェブアプリケーションをホスト」を再実行する。<br>
　もしくはAmplify用のロールにアタッチされているポリシーを修正する。<br>