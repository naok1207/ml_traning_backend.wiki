
#### 参考
https://zenn.dev/ryouzi/articles/cd6857c08e60e7

https://qiita.com/souhei-etou/items/95e8bcb3a54dcfc942d8

#### エラー対処
[![Image from Gyazo](https://i.gyazo.com/163aa40178c1227cde2922e8566ffb39.png)](https://gyazo.com/163aa40178c1227cde2922e8566ffb39)
このようなエラーが出るためエラー分の通りplatformを追加し、Gemfile.lockを更新

```
bundle lock --add-platform x86_64-linux
```