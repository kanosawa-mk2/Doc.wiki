## HTML5
```
<!DOCTYPE html>
<html>
<head>
     <meta charset="UTF-8">
     <title>サンプル</title>
     <script>
          // 関数を記述する
          function test(){
               return 'Hey!!';
          }
     </script>
</head>
<body>
     <script>
          // Webページを 動的にJavascriptで作成する場合
          document.write('<hr>');
          document.write('Hello world!!');
          document.write('<hr>');
          document.write(test());
     </script>
     <h>test</h>
     <script>
          //ここに通常のJavaScriptを記述する
         
     </script>
</body>
</html>
```

###  JSサンプル
```
<!DOCTYPE html>
<html>
<head>
     <meta charset="UTF-8">
     <title>サンプル</title>
     <script>

     </script>
</head>
<body>
     <script>
        var scope = 'Global';
        function getValue() {

            document.writeln(scope);
            var scope = 'Local';
            return scope;
        }
        document.writeln(getValue());
        document.writeln(scope);
     </script>
     <h>ローカル変数は関数全体で有効</h>
</body>
</html>
```