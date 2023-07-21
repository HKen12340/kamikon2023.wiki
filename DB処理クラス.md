開発方法について
実際にデータを表示する部分とDBにアクセスして、データを入出力を行う部分に分ける。


DB処理について


## Userクラス (User_modle.php)
User関連のDB処理を担当する インスタンス化した時点ですでにDBに接続されている 


### user_login(メールアドレス,パスワード) 
引数に渡されたメールアドレスとパスワードでログイン判定を行う 


メールアドレスとパスワードが合っていれば、trueを返す。
間違っていれば、falseを返す。


### user_info(ID) 
IDで指定されたユーザーの情報を取得する 


### create_user(ユーザー名,メールアドレス,パスワード) 
ユーザ登録を行う

### delete_user(ID) 
IDで指定されたユーザを削除する 


## sql_modelクラス(sql_model.php)
様々な場面でのDB処理を担当する 
インスタンス化した時点ですでにDBに接続されている 

### select_sql(select文,SQL引数(複数可)) 
引数で渡されたselect文を実行して、 結果を二次元配列で返す 

### query(SQL文,SQL引数(複数可)) 
insert文、update文,delete文と引数と渡して実行する



## validationクラス(validation.php)
バリデーションを担当するクラス
インスタンス化した時点ですでにDBに接続されている 

### name_dupcheck(ユーザー名)
ユーザ名(ニックネーム)が重複しているか検証する
重複していればtrueを返して、重複していなければfalseを返す

### mail_dupcheck(メールアドレス)
メールアドレスが重複しているか検証する
重複していればtrueを返して、重複していなければfalseを返す


## Recipe_modelクラス(recipe_model.php)
レシピの管理を担当するクラス
インスタンス化した時点ですでにDBに接続されている 


### recipe_getList(ページ数)
レシピを1ページに6件、連想配列で呼び出す
公開フラグ(Release_flag)が0の場合のカラムは除く
```
呼び出し方
require("config/recipe_model.php");
  $recipe = new Recipe_model;
  $result = $recipe->get_recipeList(1);
  foreach($result as $res){
    print '<p>'.$res["recipe_name"].'</p>';
 }
```

呼び出せる要素
|recipe_id |レシピ用ID|
|-|-|
| recipe_name|レシピの名前|
|icon|レシピ一覧ページ用の画像URL|



### recipe_get(recipe_id)
レシピ1件の詳細情報を呼び出す


呼び出し方
```
require("config/recipe_model.php");
  $recipe = new Recipe_model;
  $result = $recipe->recipe_get(1);
 
print $result[recipe_name];
```

呼び出せる要素
|id|レシピ用ID|
|-|-|
| user_id|レシピ著者のユーザID|
|recipe_name|レシピの名前|
|introductions|レシピの紹介文|
|material_names|材料をCSV形式でまとめたもの|
|amounts|材料の必要量をCSV形式でまとめたもの|
|procedures|料理方法をCSV形式でまとめたもの|
|Release_flag|公開されていれば1、非公開なら0|
|create_at|レシピの作成時間|