第１１章

問1. psqlを使って、PostgreSQLに接続するためのコマンドを実行して、実行コマンドをtimesに書いてください。
psql -d postgres

問2. psqlでの接続を切断するためのコマンドを実行して、実行コマンドをtimesに書いてください。
\q

問3. psqlで、データベースの一覧を表示するためのコマンドを実行して、実行コマンドをtimesに書いてください。
\l

問4. psqlで、myappというデータベースに接続するためのコマンドを実行して、実行コマンドをtimesに書いてください。
\c myapp

問5. psqlで、myappというデータベースに接続したのち、テーブルの一覧を確認するためのコマンドを実行して、実行コマンドをtimesに書いてください。
\d

**create database, table**

問1. boardという名前のデータベースを作成してください。作成したクエリをtimesに書き込んでください。
create database board;

問2. boardデータベースに、次のカラムを持つ「blogs」テーブルを作成してください。作成したクエリをtimesに書き込んでください。
create table blogs(
id serial not null primary key,
title varchar(60) not null,
content text not null);

**ここからは、myappデータベースに接続して実行します。**

問1. 次のようなデータを、usersテーブルに挿入するクエリを実行してください。実行したクエリを、timesに書いてください。
insert into users (name,email,password) values('金城','oshiro@mail.com','oshiro');

問2. insertでは、複数のデータを1回のinsert文で挿入することができます。次のデータをusersテーブルに1回で挿入してみましょう。実行したクエリを、timesに書いてください
insert into users (name,email,password) 
values('金城','kinjo@mail.com','kinjo'),
('宮城','miyagi@mail.com','miyagi'),
('島袋','shimabukuro@mail.com','shimabukuro');

**select**

問1. user一覧を取得するselect文を実行してください。実行後、実行したクエリと実行結果をtimesに書いてください。
select * from user;

問2. userの中で、idが4以上のuserを全て取得するselect文を実行してください。実行後、実行したクエリと実行結果をtimesに書いてください。
select * from users
where id => 4;

問3. where句では、文字列の部分一致でデータを取得することができます。LIKE句という書き方を使って、emailの中に「shiro」という文字が入るユーザーの一覧を取得するselect文を実行してください。実行後、実行したクエリと実行結果をtimesに書いてください。
select * from users
where email like '%shiro%';

**update**

問1. 大城さんのpasswordをoshiropassに変更するためのupdate文を実行してください。実行後、実行したクエリと実行結果をtimesに書いてください。
update users set password = 'oshiropass'
where email = 'oshiro@mail.com';

**delete**
問1. 島袋さんのレコードを削除するためのdelete文を実行してください。実行した後、実行したクエリと実行結果をtimesに書いてください。
delete from users
where name = '島袋';

第13章

# 12. ログインシステム

問1. app.rbからPostgreSQLのデータベースの接続するためには、クライアントを作成する必要があります。このクライアントを作成するためのプログラムを、timesに書いてください。
client = PG::connect(
　:host => ENV.fetch("DB_HOST","localhost"),
:user => ENV.fetch("DB_USER","codebase"),
:password => ENV.fetch("DB_PASSWORD",""),
:dbname => ENV.fetch("DB_NAME","mysql")
)
end
ヒント: PG::connectionを使います

問2. 以下の行動を、Sinatraでログインシステム(アカウントの作成から、ログイン・ログアウトまで)を構築する際に必要な順番に並べてください。(答えは一つではありません)
6,9,10,11,5,1,8,2,3,4,7
1. app.rbにリダイレクト先のルーティングである、GET /mypageのルーティングを作成する
2. app.rbに、DBのusersテーブルから、入力情報を元にIDとパスワードが一致しているユーザーを抽出するためのselect文を実行するプログラムを記述する
3. views/signup.erbに、アカウント作成用の情報を入力するフォームを作成する
4. views/signin.erbに、ログイン用の情報を入力するフォームを作成する
5. app.rbにDELETE /logoutのルーティングを作成する
6. app.rbにGET /signinのルーティングを作成する
7. すでに作ってある views/layout.erbに、ログアウト用のフォームを作成する
8. app.rbに、DBのusersテーブルにユーザー情報を挿入するためのinsert文を実行するプログラムを記述する
9. app.rbにPOST /signinのルーティングを作成する
10. app.rbにGET /signupのルーティングを作成する
11. app.rbにPOST /signupのルーティングを作成する

問1. 次のうち、Rubyのプログラムにおいて、SQLインジェクション攻撃が可能な、危険なSQL文字列はどれでしょうか。1つ選んで、timesに書いてください。
ans = 1
1. "SELECT * FROM users WHERE email = '#{name}' AND password = '#{password}';"
2. "SELECT * FROM users WHERE email = $1 AND password = $2;"
3. "DROP TABLE users;"

問2. 問1のようなSQL文字列が危険な理由を、timesに書いてください。また、具体的に危険な入力値も同様に書いてください。
エスケープ処理がされていないから
'1' or '1' = '1'--

問3. 攻撃可能なセキュリティ上のリスクがある、という意味を持つ言葉はなんでしょうか。timesに書いてください。
脆弱

問4. ユーザーからの投稿内容を、そのまま受け入れてscriptタグなどを投稿できてしまう<問3の答え>のことを、何<問3の答え>というでしょう。timesに書いてください。(例えば、問3の答えが「エラー」であれば、○○エラー、のように回答してください)
XSS脆弱性

問5. サービスが生成したフォームではないところからPOSTされたデータを許容してしまう<問3の答え>のことを、何<問3の答え>というでしょうか。timesに書いてください。
CRSF脆弱性

問6. <問4の答え>や<問5の答え>があることによって、どういう被害が生まれることがあるでしょうか。それぞれの被害の具体的な例を、timesに書いてください。
XSS脆弱性：アカウント乗っ取り
CRSF脆弱性：ユーザーなりすまし

問7. データベースに、パスワードを、なんの加工もせずに書き込むのは、サービス責任とセキュリティ上の2つの観点から非常に危険です。

パスワードの暗号化をする方法をtimesに書き込んでください。また、暗号化したパスワードを使って、どのようにしてログインを実現するのかも、書き込んでください。
Digest::SHA.hexdigest("")で暗号化
ユーザーが送ったパスを暗号化し、データベースに登録されている暗号と照合する

問8. Rubyのプログラムでは、環境変数にアクセスすることができます。次の環境変数にアクセスする方法をtimesに書きましょう。

1. DB_HOST
2. DB_PORT
3. DB_USER
4. DB_PASSWORD
5. MY_FAVORITE_NEW_ENVIRONMENT_DATA

ENV.fetch()

問9. 次の環境変数を、Terminalで追加する方法を、timesに書きましょう。また、その環境変数が追加されているかどうかを確認する方法もtimesに書きましょう。(具体的な変数の値は何でもいいです)

1. DB_HOST
2. DB_PORT
3. DB_USER
4. DB_PASSWORD
5. MY_FAVORITE_NEW_ENVIRONMENT_DATA

export DB_HOST =""
echo $DB_HOST




