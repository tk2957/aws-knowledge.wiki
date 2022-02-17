## JavaからRDS for PostgreSQLにJDBCで接続する
***
<span style='color: #ff0000;'>※本手順はAWSアカウントおよびIAMユーザの作成、必要なIAMポリシーがIAMユーザに対して割り当てられていることを前提とする</span><br>
* **アクセスの流れ**<br>
Cloud9に配置したjavaプログラムから同じVPC内のRDSへJDBC経由でSQLを実行する。<br>
![img](img/aws14-1.jpg)<br>
* **Cloud9の環境設定**<br>
    Cloud9およびRDSの構築は完了している前提で記載してます。<br>
    RDS for PostgreSQLの構築は[Note14](Note14)を参照。<br>
    ①AWSコンソール画面からcloud9のIDE画面を開く<br>
    ②PostgreSQL13をインストール<br>
    本手順で下記コマンドを実行してpostgreSQL13をインストールします。
    ```
    $ amazon-linux-extras
    $ sudo amazon-linux-extras install postgresql13
    ```
    ※yumでもインスール可能ですがインストール可能なバージョンが少し古いため（13のインスールはダメでした）Amazon Linux2で用意されているExtras Library と呼ばれるパッケージ群からインストールしてます。<br><br>
    ③Cloud9にJavaをインストール<br>
    Cloud9にはデフォルトでJavaがインスールされていますが、本手順では別のバージョン(Jave8)をインストールして使用します。<br>
    インストールおよび別のバージョンへの切り替え方法は下記リンクの公式ドキュメントを参照してください。<br>
    https://docs.aws.amazon.com/ja_jp/cloud9/latest/user-guide/sample-java.html
    <br>
    ④Javaの環境変数を設定<br>
    ```
    $ sudo vi ~/.bash_profile
    ```
    ```
    //環境変数
    JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.144-0.b01.el7_4.x86_64
    PATH=$PATH:$HOME/.local/bin:$HOME/bin::$JAVA_HOME/bin
    export CLASSPATH=.:$JAVA_HOME/jre/lib:$JAVA_HOME/lib:$JAVA_HOME/lib/tools.jar 
    ```
    ⑤環境変数の読み込み
    ```
    $ source ~/.bash_profile
    ```
    ⑤jdbcをCloud9へアップロード<br>
    下記サイトからjdbcをダウンロードしてCloud9のIDE画面上部にある「File > Upload Local FIles」から任意のディレクトリへアップロード。<br>
    https://jdbc.postgresql.org/download.html
    <br>
* JavaプログラムからPostgreSQLへSQLを実行<br>
    ①jdbcを配置したフォルダ内にアクセス用のjavaプログラムを作成<br>
    下記のサンプルを参考にしてください。<br>
    ``test.java``
    ```
    import java.sql.Connection;
    import java.sql.DriverManager;
    import java.sql.ResultSet;
    import java.sql.SQLException;
    import java.sql.Statement;

    public class test {
        public static void main(String[] args) {
            Connection conn = null;
            Statement stmt = null;
            ResultSet rset = null;

            //接続文字列
            String url = "jdbc:postgresql://DBのエンドポイント:5432/データベース名";
            String user = "postgres";
            String password = "postgres";

            try{
                //PostgreSQLへ接続
                conn = DriverManager.getConnection(url, user, password);

                //自動コミットをOFF
                conn.setAutoCommit(false);

                //SELECT文を実行
                stmt = conn.createStatement();
                String sql = "SELECT文";
                rset = stmt.executeQuery(sql);

                //SELECT結果受け取り
                while(rset.next()){
                    String col = rset.getString(1);
                    System.out.println(col);
                }
            }
            catch (SQLException e){
                e.printStackTrace();
            }
            finally {
                try {
                    if(rset != null)rset.close();
                    if(stmt != null)stmt.close();
                    if(conn != null)conn.close();
                }
                catch (SQLException e){
                    e.printStackTrace();
                }

            }
        }
    }
    ```
    上記のサンプルコードを引用したサイトはhttps://qiita.com/です。 <span style="font-size: 50%">[注1](#note1)</span>
    <br><br>
    ②jdbcのクラスパスを含めてjavaファイルをコンパイル
    ```
    $ javac -classpath postgresql-42.2.24.jre6.jar test.java
    ```
    ③javaを実行して結果を確認
    ```
    $ java -classpath postgresql-42.2.24.jre6.jar: test
    ```
<br>
参考：<br>
<a id="note1">注1</a>）

[Qita JavaからPostgreSQLへ接続 JavaからPostgreSQLへ接続する 2022年2月17日](https://qiita.com/mimitaro/items/7628c86ad8c69dfd3f03)
<br>
