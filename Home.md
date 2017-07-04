Welcome to the wpdb_custom wiki!

## Todo:
* insertしたあと、$insert_idで、AUTO_INCREMENTのを取るようにする
* 値をキャッシュして、同じプロセス内で複数回呼ばれてもDBには一回しかアクセスしないようにする
* エラー処理をもっとちゃんと書く。実行したクエリ、エラー内容、etc...
* 存在しないテーブルにinsertすると$row==0になるが、何もエラーを吐かずにはまるので対策する
* CREATE失敗した場合もエラー処理が甘い（同じカラムを二重で書いてcreateしてしまった場合、duplicate column name: hoge:を発生させるが、wpdbではピックアップできなかった。 ）
* createはプラグインのplugin_activateフックとかに引っ掛けるようにする