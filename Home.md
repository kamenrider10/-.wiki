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
