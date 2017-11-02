- css  
rmdformatsで生成されるhtmlについて  
コードの色が違うと見栄えがだいぶ違うと思うので  
タグ要素がpreはコードのみなので、pre指定でコードの色変更が可能，rコードの部分はclassにrが入っているので.rで個別指定できる    
で下記がサンプル  
```
pre { color: #1f1c1b; background-color: #f0f8ff; }  
pre.r { color: #1f1c1b; background-color: #e6e6fa; }
```