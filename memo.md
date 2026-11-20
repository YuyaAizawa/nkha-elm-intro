# メモ
思い付きなどを書く



## 入れたいもの
- コレクションデータ構造
  - List, Set, Dictの使い方比較
- TEA
  - 型注釈はreplを終えてから
  - model, view, update
  - Html.Nodeの構造
- 実際のコードの雰囲気
  - 自分の書いたコードのgithubリンクを貼って見れるように
- 演習問題
- ElmPorkerを簡素化したやつを実践編で出すといいかも
  - であれば演習問題は飛ばして早めにEllieでの作業に



## 決めるべきこと
- ライセンス ← なくても困らん
- permalink対応 ← なくても困らん



## 後半に入れたい内容
- データの保存
  - URLに入れる
  - jsと連携してloaclStrage

- 手札入れ替え
  - 山札リストハードコード
    - 機能追加の開発ループに慣れる用
    - 乱数要素なし
    - 引き直しで足りなくなったらDebug.todo
  - seed入れて山札シャッフル
  - TEAのRandomを使う←これどうしよう
    - advancedな内容
    - これは「実践編プラスアルファ」ページを作る
  - Rand aの関数をnextで自力実装→nextIntを切る→andThenとmap
  - 画面遷移に基づいたModelとupdate
  - Random.GeneratorとBrowser.element

- 役の判定
  - 画面遷移
    - 画面に合わせたModel
    - Model毎のupdate
  - 判定画面  

## Markdownに追加した記法

### コード，表，リストのキャプション

コードブロック，表，リストの前の強調のみからなる段落はキャプションとして扱われる．
キャプションはリンクできる．

**アルゴリズム1**
```
code
code
code
```

[例のアルゴリズム](#アルゴリズム1)

### answer, details, spoiler ディレクティブ

:::answer[解答例]
```
解答のコード
```
コードの解説
:::

のように記述して，ネタばれ防止のブロックを作れる．
ラベルを付けないとそれぞれ既定のsummaryになる．

キャプションは内部でも有効でリンクもできる．

### note, caution, coffee-break ディレクティブ

本文から外れた話題を分離する視覚的な囲み

:::note[補足的な話題]
補足説明です。
:::

:::caution[注意する点]
間違えやすい点です。
:::

:::coffee-break[コーヒーブレイク的話題]
脱線した話です。
:::



## html生成

node convert.js
