# 概要
会社に入ってプロジェクトにアサインされました。
その際にPCの貸与がある会社とそうでない会社があります。PC貸与はいいのですが、
問題は自分のPCで作業をする時です。
個人用のGitHubと仕事用のGitHubがごっちゃになってしまうことです。
間違えて業務の実装が個人のGitHubに反映されたらインシデントなってしまいます。
そうならないためにGitHubの個人用と仕事用に分ける方法をここに書いていきます。

### 想定
Macを想定しています。

# 理想の状態(どういう状態なら問題ないか)
自分のPC名はtaroにします。
```
taro@MacBook-Pro-3 ~ % ls
Applications	Downloads	Music		git		work
Desktop		Library		Pictures	Documents	Movies
```
この状態で***workの中のファイルを会社のアカウントと連携する***ようにしていきます。

# グローバルの設定の確認
グローバルの設定とは、Git全体（PC全体）で使用されるユーザー情報などの設定の設定のことです。基本設定は自分のアカウントの設定になっていることが前提です。もし会社のアドレスなどになっている状態で個人開発をすると
会社のGitHubなどに自分のアドレスがpushされてしまったりします。💦
- ***グローバルの設定の確認***
```
git config --global user.name
git config --global user.email
```

- ***グローバルの設定をする***
```
git config --global user.name “個人アカウント”
git config --global user.email “個人アドレス”
```



# 資料

https://zenn.dev/taichifukumoto/articles/how-to-use-multiple-github-accounts#%E3%80%902021%2F7%2F6-%E8%BF%BD%E8%A8%98%E3%80%91%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%94%E3%81%A8%E3%81%AB-github-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%82%92%E8%87%AA%E5%8B%95%E7%9A%84%E3%81%AB%E5%88%87%E3%82%8A%E6%9B%BF%E3%81%88%E3%82%8B%E8%A8%AD%E5%AE%9A