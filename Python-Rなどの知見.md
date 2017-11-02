- Rmd  
Rmdのチャンクのコードを実行した場合、現在のディレクトリではなく，Rmdのコードのある部分で実行される  
多分新しいバージョンから
- css  
rmdformatsで生成されるhtmlについて  
コードの色が違うと見栄えがだいぶ違うと思うので  
タグ要素がpreはコードのみなので、pre指定でコードの色変更が可能，rコードの部分はclassにrが入っているので.rで個別指定できる    
で下記がサンプル  
```
pre { color: #1f1c1b; background-color: #f0f8ff; }  
pre.r { color: #1f1c1b; background-color: #e6e6fa; }
```


- yaml  
rmdformatsのtocにて，日本語を用いていると参照ページがずれるが，yamlに下記を追加すると解消される．
```
pandoc_args: [
        "--from", "markdown+autolink_bare_uris+tex_math_single_backslash-implicit_figures"
        ]
```