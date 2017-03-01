Welcome to the TransactionManager wiki!

# 準備

## DockerでMySQLサーバ準備する

```
  docker create --name mysql_test1_storage hidetarou2013/mysql-storage
  docker run --volumes-from mysql_test1_storage --name mysql_test1 -p 13306:3306 -e MYSQL_ROOT_PASSWORD=mysqladmin -e MYSQL_USER=kenshuu -e MYSQL_PASSWORD=kenshuu -e MYSQL_DATABASE=test1 -d hidetarou2013/mysql-server:BASE
  
```

mysql_test1

これをフロント側にＮＡＰＴで出す。
13306

## GitHub
https://github.com/hidetarou2013/TransactionManager

```
git clone git@github.com:hidetarou2013/TransactionManager.git
```

## Angular App Start

```
$ pwd
/c/Users/maekawa/github/TransactionManager/angular

maekawa@maekawa-PC MINGW64 ~/github/TransactionManager/angular (maekawa)
$ npm start
```

## Tomcat8 Start

```

```

# trouble

## mvn clean install

```
[vagrant@localhost ~]$ docker-enter j8t8m3_broadleaf
root@bb59acf21c91:/# cd /work/angular2/TransactionManager
root@bb59acf21c91:/work/angular2/TransactionManager# pwd
/work/angular2/TransactionManager
```

```
[INFO] --- frontend-maven-plugin:1.0:npm (npm build) @ transactionManager ---
[INFO] Running 'npm run build' in /work/angular2/TransactionManager/angular
[INFO]
[INFO] > angular@0.0.0 build /work/angular2/TransactionManager/angular
[INFO] > ng build
[INFO]
[INFO] (node:229) fs: re-evaluating native module sources is not supported. If you are using the graceful-fs module, please update it to a more recent version.
[INFO] Could not start watchman; falling back to NodeWatcher for file system events.
[INFO] Visit http://ember-cli.com/user-guide/#watchman for more info.
[INFO] Build failed.
[INFO] The Broccoli Plugin: [Funnel] failed with:
[INFO] Error: ENOENT: no such file or directory, lstat 'typings'
[INFO]     at Error (native)
[INFO]     at Object.fs.lstatSync (fs.js:982:18)
[INFO]     at symlink (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/symlink-or-copy/index.js:60:26)
[INFO]     at symlinkOrCopySync (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/symlink-or-copy/index.js:55:5)
[INFO]     at /work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/broccoli-plugin/read_compat.js:58:9
[INFO]     at lib$rsvp$$internal$$tryCatch (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1036:16)
[INFO]     at lib$rsvp$$internal$$invokeCallback (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1048:17)
[INFO]     at lib$rsvp$$internal$$publish (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1019:11)
[INFO]     at lib$rsvp$asap$$flush (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1198:9)
[INFO]     at _combinedTickCallback (internal/process/next_tick.js:67:7)
[INFO]     at process._tickCallback (internal/process/next_tick.js:98:9)
[INFO]
[INFO] The broccoli plugin was instantiated at:
[INFO]     at Funnel.Plugin (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/broccoli-plugin/index.js:10:31)
[INFO]     at new Funnel (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/broccoli-funnel/index.js:44:10)
[INFO]     at Angular2App._buildInputTree (/work/angular2/TransactionManager/angular/node_modules/angular-cli/lib/broccoli/angular2-app.js:93:7)
[INFO]     at new Angular2App (/work/angular2/TransactionManager/angular/node_modules/angular-cli/lib/broccoli/angular2-app.js:51:41)
[INFO]     at module.exports (/work/angular2/TransactionManager/angular/angular-cli-build.js:10:10)
[INFO]     at Class.setupBroccoliBuilder (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/angular-cli/lib/models/builder.js:55:19)
[INFO]     at Class.init (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/angular-cli/lib/models/builder.js:89:10)
[INFO]     at new Class (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/core-object/core-object.js:18:12)
[INFO]     at Class.run (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/angular-cli/lib/tasks/build.js:15:19)
[INFO]     at /work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/angular-cli/lib/commands/build.js:32:24
[INFO]     at lib$rsvp$$internal$$tryCatch (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1036:16)
[INFO]     at lib$rsvp$$internal$$invokeCallback (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1048:17)
[INFO]     at /work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:331:11
[INFO]     at lib$rsvp$asap$$flush (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1198:9)
[INFO]     at _combinedTickCallback (internal/process/next_tick.js:67:7)
[INFO]     at process._tickCallback (internal/process/next_tick.js:98:9)
[INFO]
[INFO]
[ERROR]
[ERROR] npm ERR! Linux 3.10.0-327.10.1.el7.x86_64
[ERROR] npm ERR! argv "/work/angular2/TransactionManager/temp/node/node" "/work/angular2/TransactionManager/temp/node/node_modules/npm/bin/npm-cli.js" "run" "build"
[ERROR] npm ERR! node v6.9.2
[ERROR] npm ERR! npm  v3.10.9
[ERROR] npm ERR! code ELIFECYCLE
[ERROR] npm ERR! angular@0.0.0 build: `ng build`
[ERROR] npm ERR! Exit status 1
[ERROR] npm ERR!
[ERROR] npm ERR! Failed at the angular@0.0.0 build script 'ng build'.
[ERROR] npm ERR! Make sure you have the latest version of node.js and npm installed.
[ERROR] npm ERR! If you do, this is most likely a problem with the angular package,
[ERROR] npm ERR! not with npm itself.
[ERROR] npm ERR! Tell the author that this fails on your system:
[ERROR] npm ERR!     ng build
[ERROR] npm ERR! You can get information on how to open an issue for this project with:
[ERROR] npm ERR!     npm bugs angular
[ERROR] npm ERR! Or if that isn't available, you can get their info via:
[ERROR] npm ERR!     npm owner ls angular
[ERROR] npm ERR! There is likely additional logging output above.
[ERROR]
[ERROR] npm ERR! Please include the following file with any support request:
[ERROR] npm ERR!     /work/angular2/TransactionManager/angular/npm-debug.log

```

Windows 7 64bit 環境ではビルド成功する。

## curl Test

+ curl http://localhost:8080/transactionManager/api/categories -i -X GET

### GET:categories 

```
$ curl http://localhost:8080/transactionManager/api/categories -i -X GET
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  1085  100  1085    0     0  67812      0 --:--:-- --:--:-- --:--:-- 1059kHTTP/1.1 404 Not Found
Server: Apache-Coyote/1.1
Content-Type: text/html;charset=utf-8
Content-Language: ja
Content-Length: 1085
Date: Wed, 01 Mar 2017 02:24:55 GMT

<!DOCTYPE html><html><head><title>Apache Tomcat/8.0.32 - Error report</title><style type="text/css">H1 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:22px;} H2 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:16px;} H3 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:14px;} BODY {font-family:Tahoma,Arial,sans-serif;color:black;background-color:white;} B {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;} P {font-family:Tahoma,Arial,sans-serif;background:white;color:black;font-size:12px;}A {color : black;}A.name {color : black;}.line {height: 1px; background-color: #525D76; border: none;}</style> </head><body><h1>HTTPステータス 404 - /transactionManager/api/categories</h1><div class="line"></div><p><b>type</b> ステータスレポート</p><p><b>メッセージ</b> <u>/transactionManager/api/categories</u></p><p><b>説明</b> <u>The requested resource is not available.</u></p><hr class="line"><h3>Apache Tomcat/8.0.32</h3></body></html>

```

### POST:add-category

```
$ curl -v -H "Accept: application/json" -H "Content-type: application/json" -X POST -d '{"name":"CD"}'  http://localhost:8080/transactionManager/api/add-category
Note: Unnecessary use of -X or --request, POST is already inferred.
* timeout on name lookup is not supported
*   Trying ::1...
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Connected to localhost (::1) port 8080 (#0)
> POST /transactionManager/api/add-category HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.49.1
> Accept: application/json
> Content-type: application/json
> Content-Length: 13
>
} [13 bytes data]
* upload completely sent off: 13 out of 13 bytes
< HTTP/1.1 404 Not Found
< Server: Apache-Coyote/1.1
< Content-Type: text/html;charset=utf-8
< Content-Language: ja
< Content-Length: 1089
< Date: Wed, 01 Mar 2017 02:48:48 GMT
<
{ [1089 bytes data]
100  1102  100  1089  100    13  34031    406 --:--:-- --:--:-- --:--:-- 68062<!DOCTYPE html><html><head><title>Apache Tomcat/8.0.32 - Error report</title><style type="text/css">H1 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:22px;} H2 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:16px;} H3 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:14px;} BODY {font-family:Tahoma,Arial,sans-serif;color:black;background-color:white;} B {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;} P {font-family:Tahoma,Arial,sans-serif;background:white;color:black;font-size:12px;}A {color : black;}A.name {color : black;}.line {height: 1px; background-color: #525D76; border: none;}</style> </head><body><h1>HTTPステータス 404 - /transactionManager/api/add-category</h1><div class="line"></div><p><b>type</b> ステータスレポート</p><p><b>メッセージ</b> <u>/transactionManager/api/add-category</u></p><p><b>説明</b> <u>The requested resource is not available.</u></p><hr class="line"><h3>Apache Tomcat/8.0.32</h3></body></html>
* Connection #0 to host localhost left intact
```

そもそもテーブル自動作成されていない。

```
mysql> use test1;
mysql> show tables;
Empty set (0.00 sec)

mysql>

```

## DDL for MySQL

```
DROP TABLE IF EXISTS Category;
-- Category
CREATE TABLE Category
(
	categoryID int NOT NULL AUTO_INCREMENT COMMENT 'categoryID',
	name varchar(50) NOT NULL COMMENT 'name',
	PRIMARY KEY (categoryID)
) COMMENT = 'Category';

DROP TABLE IF EXISTS Transaction;
-- Transaction
CREATE TABLE Transaction
(
	transactionID int NOT NULL AUTO_INCREMENT COMMENT 'transactionID',
	item varchar(50) NOT NULL COMMENT 'item',
	price decimal(10,0) NOT NULL COMMENT 'price',
	categoryID int NOT NULL COMMENT 'categoryID',
	date datetime NOT NULL COMMENT 'date',
	PRIMARY KEY (transactionID)
) COMMENT = 'Transaction';

ALTER TABLE Transaction
	ADD FOREIGN KEY (categoryID)
	REFERENCES Category (categoryID)
	ON UPDATE RESTRICT
	ON DELETE RESTRICT
;
```

## A5M2にてデータ投入

それでも、curl で取得できない。同じエラー：４０４
なぜ？
