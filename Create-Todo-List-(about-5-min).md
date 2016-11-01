5分でTODOリストっぽいものつくれちゃうぜってことでメモ。

1. インタラクティブモードに入る  
  `$ grails`

2. ドメインの生成  
  `grails> create-domain-class todo`

3. `Todo.groovy`に１行追記  
  `class Todo`の真下に`String text`を追記

4. スキャッフォルド！！  
  `grails> generate-all packageName.Todo`  
  （パッケージ名は適当に自分の環境のものにあわせてね）  
  （もしかしたらpackageNameなくてもいけるかも…）

5. 起動  
  `grails> run-app`

6. アクセス  
  `http://localhost:8080/todo/index`

完成★
