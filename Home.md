# Memo

- 定数化（し忘れがち）
- 冗長な一時変数はいらない
- 後々のことを考えると、`onOptionsItemSelected()`のid取得後の処理は`switch`で書いた方が良い
- [コーディング規約（参考にしよう）](https://github.com/cookpad/styleguide/blob/master/java.ja.md)
- [スプラッシュ画面はAndroidでは推奨してない（初期表示のなんか処理してる間に表示するための画面だしね）](http://qiita.com/glayash/items/646e5c0d5de82cfc17bc)
- [アイコン作れるやつ（今後使ってみよう）](https://github.com/konifar/android-material-design-icon-generator-plugin)
- [.gitignoreに追記した後にすること](http://qiita.com/yuuAn/items/b1d1df2e810fd6b92574)
- 文言はstring.xmlでまとめておくと、後々文言のみをなおしたいってなったときにラクチン
- idはユニーク
- `layout_marginEnd`は昔のOSでは使えない
- string.xmlでは`%s`、`%d`とかが使える
- `default: break;`は「defaultでは何の処理もしません」っていう意思表示
- [メソッド名のつけ方に迷ったらここみとく](http://qiita.com/KeithYokoma/items/2193cf79ba76563e3db6)
- 変数名をつけるとき、 `TextView lastMonth = ほにゃらら;` よりも `TextView lastMonthTextView = ほにゃらら;` の方がGood

---
- 早期returnのほうが見やすい
- `Button button = (Button) findViewById(R.id.button);` でキャストしなくてはいけない理由は、 `setOnClickListener`が `Button` じゃないと使えないから。むしろ `setOnClickListener` を使わないんだったらキャストする必要もない？！
