wiki書くだけのリポジトリ

ここでは残しておきたいサイトやメモなど記載

## よく見ているサイト

[Unityリファレンス](https://docs.unity3d.com/ja/2019.1/ScriptReference/index.html)

[テラシュールブログ](http://tsubakit1.hateblo.jp/)

[(:3 kanのメモ帳](http://kan-kikuchi.hatenablog.com/)

## 参考もしくは使わせてもらっているコードもしくはアセットなど

[Unity-Excel-Importer-Maker](https://github.com/tsubaki/Unity-Excel-Importer-Maker)  
Exsel→SriptableObjectの変換をしてくれる

[TextMeshPro uGUI](http://kan-kikuchi.hatenablog.com/entry/TextMeshPro)

[SourceTreeにおける.gitignore設定方法と注意点](https://qiita.com/hainare/items/81435ac6912f2976cc9f)  
SouceTreeでの操作方法+gitignoreの設定方法  
ProjectによりけりですがUnityはAssetsとProjectSettings以外は自動で生成してくれるので  
gitignoreには以下の物を設定するのが良さそう  

```
Library/
Logs/
Packages/
Temp/
obj/
.vs/
```