# かっこいい秘密組織のためのかっこいいプログラミング言語入門 Elm 編 実践

後半では，関数型言語でのアプリ作成を，ポーカーアプリの作成を通して学びます．

[よく使うリンク](../#よく使うリンク)のEllieで成果物を共有しながら進めて行きます．



## Ellieを触る

Ellieを開いてサンプルコードを確認しましょう．左側にコード(ELM, HTML)，右側に実行結果のボタンと数字が出ているはずです．

左のコードを弄って，COMPILEを押すと右側で動かす（もしくはコンパイルエラーが出る），というのを繰り返してアプリを作っていきましょう．

他の人の作ったパッケージのimportや，DEBUGの支援，外部から読み込んだ関数にカーソルを合せるとドキュメントへのリンクが出てくる便利機能もありますが，必要になったらで良いでしょう．

今は，右の「+1」「-1」のボタンをポチポチして，それらの間の数字が増減することを確かめ，左のコードがもうアプリとして動作するものだということに納得して先に進みます．



## サンプルコードのアウトライン

ここでは，このサンプル（カウンター）を元に，アプリを作るときのコードの全体像を説明します．

上から

- module
- import
- 型と関数（とports）

を並べます．

型と関数はreplでやったものと同じです．moduleも，1ファイルでプログラムが完結する場合は，このままコピペで問題ないので，しばらくはおまじないとしておきましょう．



## import

[外部モジュール関数の呼出し](../#外部モジュール関数の呼出し)で，「モジュール」という名前を分ける機構があることを学びました．`List.map`などはそのまま使えましたが，一般のモジュールはimportと書いてからでないと使えません．

例えば，
```elm
import Browser
```
と書いているので，最下部で`Browser.sandbox`と関数を使えているわけです．

このようにして外部モジュールをimportします．

### exposing

もう少しimportを見ていきましょう．

```elm
import Html exposing (Html, button, div, text)
```

`exposing`とありますね．後ろに型や関数名を指定すると，それらをモジュール名を省略して呼ぶことができるようになります．

例えば，`view`関数の`div`は，本来`Html.div`と書く必要があります．

```elm
view : Model -> Html Msg
view model =
    div []
        [ button [ onClick Increment ] [ text "+1" ]
        , div [] [ text <| String.fromInt model.count ]
        , button [ onClick Decrement ] [ text "-1" ]
        ]
```

これを`exposing`によって，このコード内で定義したかのように`div`だけで関数を使えるようになります．

`exposing`にはそのモジュール内全部を対象にする，`(..)`という指定もあります．ただ，何を使えるのか把握しきれないので，個人的には使うのは`Html`モジュールくらいです（HTMLの各種タグが入っていて，種類が多く，列挙が面倒なため）．

自分で定義した名前が`exposing`した名前と衝突した場合，自分で定義した方が優先されます．

:::note[exposing (..)での名前の衝突]
実は同じ関数名を含む複数のモジュールを`exposing (..)`することもできます．ただし，衝突している名前を「使った」ときはコンパイルエラーとなります．エラーメッセージには対処法のほか，「複数`exposing (..)`はしない方がいい」というアドバイスもあります．
:::

### as

より短く外部の関数名や型名を指定したい場合の他の選択肢として，`as`を使ったモジュールの別名があります．

サンプルに
```elm
import Html.Events exposing (onClick)
```
とあるように，`onClick`の属するパッケージは`Html.Events`という名前です．

某魔法使いのおばあさんのごとく「`Html.Events`というのかい．贅沢な名だね．今からお前の名前は`E`だ．」という気持ちになったら，以下のように書きます．

```elm
import Html.Events as E
```

こうすると`E.onClick`で呼び出せます（別に名前を奪ってはいないので，`Html.Events.onClick`も使えます）．

別名は1文字でなくても良いですが，大文字ではじめる必要があります．違反すると，例によって丁寧なエラーメッセージが表示され，どんな略称が使われているのかの例が見れます．やってみましょう．

`as`もまた既存の名称と衝突させることができ，例えば以下のように，せっかくevanzが分類したモジュールを混ぜ合せる冒涜的行為も可能です．

```elm
import Html.Events as Html
```



## The Elm Archtecture（TEA）

`module`はコピペ，`import`も使える，型も関数も書けるので，文法的にはもうアプリを書けますが，まだどうアプリになるのかがピンとこないと思います．今までやってきたのは純粋な関数を定義する方法なので，アプリのような状態の管理と書き換えは守備範囲外です．

そこで出てくるのがElmのフレームワーク部分，TEA（ティー）と呼ばれる特徴的な仕組みです．

TEAは`Model`, `View`, `Update`という要素からなります．

- **Model**: アプリの状態を表す型
- **View**: 状態をHTMLに変換する関数
- **Update**: 状態を更新する関数

サンプルコードと共に見ていきましょう．（サンプルが荒れ果ててしまった人はEllieのページを開き直してください．）



## Model TEA

Modelはアプリの全状態を表す型です．

```elm
type alias Model =
    { count : Int }
```

サンプルでは，カウンターの数値だけが入ったレコード型です．カウンターアプリなので，現在のカウント中の数値だけが状態の全て，ということです．

Modelはレコード型である必要はありませんし，何なら`Model`という型名は必須ではありません．しかし，役割が分かりやすいように`Model`と名付けておくとよいでしょう．雑多なデータを全部入れるので，それぞれに名前を付けられるレコード型も無難な選択です．

### init

Modelは型だけでなく，初期値も必要になります．`Model`型の（定数）関数として用意します．

サンプルでは`initialModel`という（定数）関数がそれにあたります．

```elm
initialModel : Model
initialModel =
    { count = 0 }
```



## View TEA

Viewは描画用の関数です．これは型が決まっていて，`model -> Html msg`です．現在のアプリの状態を引数にとって，描画用のHtmlを返す関数です．

2つの型変数，`model`と`msg`がありますが，アプリごとに型を決めるために，フレームワークでは型変数となっています．もちろん，今回の`model`は先ほどの`Model`を使います．

`msg`は状態を更新する指示の型なのですが，**Update**と一緒に見た方が分かりやすいので，一旦わきに置きましょう．`List a`が何かのリストであるように，`Html msg`も何かのHtmlです．

`view : model -> Html msg`は，アプリの状態を引数にとってHTMLを返す関数なのだ，と意識しながら実装を見ましょう．

```elm
view : Model -> Html Msg
view model =
    div []
        [ button [ onClick Increment ] [ text "+1" ]
        , div [] [ text <| String.fromInt model.count ]
        , button [ onClick Decrement ] [ text "-1" ]
        ]
```

何やら複雑そうですが，文法の知識で構造を読む良い練習です．

はじめの行は型注釈で，続く行からが関数本体です．

`view`という名前の関数で，引数，`model`があり，これは型注釈と見比べると`Model`型とわかります．ということはイコールの右辺は残った`Html Msg`型です．

右辺は（改行も含みますが）`div`と2つのリストが「ならんで」いるので，関数適用だとわかります．

あとは各関数の中身なのですが，出力結果を見る方が分かりやすいので，HTMLを先に見ましょう．（ブラウザの開発者ツール（F12）などで確認できます）

```html
<div>
  <button onClick=｛Incrementのイベント｝>+1</button>
  <div>｛model.countの内容｝</div>
  <button onClick=｛Decrementのイベント｝>-1</button>
</div>
```

HTMLに習熟した人であれば，もう使い方が分かったかもしれません．`div`，`button`の各関数はタグと対応し，引数の2つのリストはそれぞれ，属性，子要素と対応します．

:::details[HTML全くわからん人へのざっくり解説]
HTMLは，そういう名前のテキストのフォーマットです．ブラウザが読んで，いい感じにレイアウトして表示するためのやつです．（今はMarkdownの方が有名かもしれません）

特徴は入れ子の構造で，箱の中に箱をいれて，文章を並べたりグループ化したりします．箱やその中身は，要素とかノードとかと呼ばれます．ブログの記事の中にタイトルと複数の段落が並んでいたり，記事自体を1ページに複数並べたり，そういうネストできるものです．

箱には，記事，段落，箇条書き，画像，ボタン…のような種別があって，`<article>...</article>`のような対で記述します．対のそれぞれを開きタグ，閉じタグと呼び，間に他の要素を記述することで入れ子になります．

各箱には属性，というものも設定できて，リンク先，大きさ，色，余白，クリックしたときの動作などを指定できます．

実際の利用では，各所の位置合わせなどのために，驚くほど深くネストされています．[Googleの検索結果ページ](https://www.google.com/search?q=google)を開発者ツールで確認してください．各ページの説明文はまるで玉ねぎの芯です．

- [公式の仕様](https://html.spec.whatwg.org/multipage/)
- びっくりするほど丁寧な[Mozillaの解説（日本語版）](https://developer.mozilla.org/ja/docs/Web/HTML)
:::

`div`にカーソル（マウスポインタでなくテキスト編集の方）を合せて出てくるリンクから，ドキュメントを参照しましょう．

説明は極めてシンプルですが，`div : List (Attribute msg) -> List (Html msg) -> Html msg`という型だけでも，`Attribure`（属性）のリストと`Html`（子要素）のリストを引数に取ることが読み取れます．

覚えておくべきは，
```html
<div {onclickとか}>
  {中に入れたい要素}
</div>
```
のようなHTMLを作りたいときは
```elm
div [{onclickとか}] [{中に入れたい要素}]
```
のようなElmコードを書けばよい，というだけです．（とりさんはよく属性の空リストを書き忘れます）  
このインターフェースはHtml全体で共通なので，HTMLに習熟している人であれば**View**は難しくないでしょう．

タグは[Html](https://package.elm-lang.org/packages/elm/html/1.0.1/Html)，属性は[Html.Attributes](https://package.elm-lang.org/packages/elm/html/1.0.1/Html-Attributes)，イベント系は[Html.Events](https://package.elm-lang.org/packages/elm/html/1.0.1/Html-Events)のモジュールにまとまっています．

### 演習 View

サンプルの`view`関数を編集し，次の動作を実現せよ．

1. -1 ボタンを2つにせよ．
2. -1 ボタンをカウンタの数だけ表示せよ．0以下の場合は表示しない．

早く終わって暇な人は，[String.repeat](https://package.elm-lang.org/packages/elm/core/latest/String#repeat)を使って，💩でカウントできるようにしてください．

:::answer[解答例]
1. 単純に2つ書けば2つになります．

```elm
view : Model -> Html Msg
view model =
    div []
        [ button [ onClick Increment ] [ text "+1" ]
        , div [] [ text <| String.fromInt model.count ]
        , button [ onClick Decrement ] [ text "-1" ]
        , button [ onClick Decrement ] [ text "-1" ]
        ]
```

2. model.count要素ならべればmodel.countつになります．
```elm
view : Model -> Html Msg
view model =
    let
      plusButton = button [ onClick Increment ] [ text "+1" ]

      countDiv = div [] [ text <| String.fromInt model.count ]

      minusButtons =
        List.range 1 model.count
        |> List.map (\_ -> button [ onClick Decrement ] [ text "-1" ])
    in
      div [] (plusButton :: countDiv :: minusButtons)
```

`List.range 1 model.count |> List.map`の代わりに，[`List.repeat`](https://package.elm-lang.org/packages/elm/core/latest/List#repeat)を使うとより簡潔です．
:::



## Update TEA

さて，最後は**Update**，状態の更新方法を定義する関数です．

型は`msg -> model -> model`です．**View**で触れたように`model`はアプリごとに定義する`Model`です．`msg`も，これまたアプリごとに定義する，更新を指示するメッセージという型です．通常`Msg`という名前で定義します．

サンプルの`Msg`の定義を見てみましょう．

```elm
type Msg
    = Increment
    | Decrement
```

カウンターアプリにとって状態の更新は2種類，`Increment`と`Decrement`と定義されています．

これを受ける`update`関数は以下のように，`Msg`の内容でmodel.countの増減が分岐します．

```elm
update : Msg -> Model -> Model
update msg model =
    case msg of
        Increment ->
            { model | count = model.count + 1 }

        Decrement ->
            { model | count = model.count - 1 }
```

また，型変数の`msg`は`update`と`view`で同じものを指定する必要があります．ボタンのHtmlの生成部分が分かりやすいでしょう．

```elm
button [ onClick Increment ] [ text "+1" ]
```

`onClick : msg -> Attribute msg`を`Increment : Msg`に適用すると`onClick Increment : Attribute Msg`となり，属性になります．関数型っぽく説明するなら，この値は「クリックしたときインクリメントの必要がある属性」となるでしょうか．

全体としてボタンは`button [ onClick Increment ] [ text "+1" ] : Html Msg`となり，`Increment`または`Decrement`のメッセージを送る可能性のある`Html Msg`という型になります．

ボタンもこの時点では何か動作をしているわけでなく，ボタンを返す関数を適用しただけです．「クリックしたときインクリメントの必要がある属性のついた，内部に"+1"とテキストのあるボタン」という値に過ぎません．

### 演習 View

サンプルの`Msg`，`update`および`view`を編集し，カウントを0にする「リセット」ボタンを追加せよ．

:::answer[解答例]

```elm
type Msg
    = Increment
    | Decrement
    | Reset


update : Msg -> Model -> Model
update msg model =
    case msg of
        Increment ->
            { model | count = model.count + 1 }

        Decrement ->
            { model | count = model.count - 1 }
        
        Reset ->
            { model | count = 0 }
        


view : Model -> Html Msg
view model =
    div []
        [ button [ onClick Increment ] [ text "+1" ]
        , div [] [ text <| String.fromInt model.count ]
        , button [ onClick Decrement ] [ text "-1" ]
        , div [] []
        , button [ onClick Reset ] [ text "リセット" ]
        ]
```

`Msg`を追加し，`update`の分岐を増やし，`view`で対応するボタンを増やせば完成です．

HTMLのbuttonはinline要素のため，そのままだと"-1"と"リセット"が横に並びます．
今回は空の`div`を挟んで雑に改行しました．
ちゃんと作るときは，buttonを他の要素で包むなり，CSSを書くなり，HTMLの作法に則るべし．
:::

### Model-View-Update

TEAのフレームワーク側から動作を見ると概ね以下のようになります．

- アプリの状態を表す`Model`型の変数を保持する
  - 初回は`init`関数から取得する
- 状態に変更があるたび`view`に渡して描画し直す
- イベントがあれば`Msg`として`update`に渡して状態を更新する

このようにして，関数を用意するだけで実際に動作するアプリを作ることができるのです．

最後にmain関数を見てみましょう．全体のコードはこの1つの関数を定義するためにあります．

```elm
main : Program () Model Msg
main =
    Browser.sandbox
        { init = initialModel
        , view = view
        , update = update
        }
```

関数`Browser.sandbox`を，初期状態を与える`init`と，描画用の`view`，更新用の`update`からなるレコードに適用しています．

全体の型は`Program () Model Msg`とあるように，3つの型引数を伴う`Program`型です（`()`の部分はJava Script側から初期値を与えるときに使う型です）．
`main`も言語内ではただの定数関数で，「これらの関数からなるプログラム」を示す値にすぎません．

`Browser.sandbox`の型は
```
sandbox :
    { init : model
    , view : model -> Html msg
    , update : msg -> model -> model
    }
    -> Program () model msg
```
となっており，引数のレコード内で`model`や`msg`がの一貫性が保証されます．

`Program`を作る関数は他にもあります．

- **sandbox**: 今回紹介した最小構成
- **element**: ページ全体でなく1要素として埋め込む用
- **document**: ページタイトルを変えられる
- **application**: URLを変えられる

このアプリ作成では基本的に`sandbox`を使う予定ですが，乱数の都合で`element`も利用するかもしれません．

----



## ポーカーアプリの仕様

今回作るのは一人用のファイブカード・ドローです．

カードを5枚引き，任意の枚数捨てて引き直し，役ができるかどうか，というものです．

役によって得点を付けて連続でゲームできるようにする，ダブルアップできるようにする，など拡張は考えられますが，まずは役を判定するところまでを目指します．



## まずは表示する

アプリを作るときは`view`から作るのがおススメです．
見えて動くとデバッグがしやすいですし，モチベになりますからね．

理由からわかるように，`view`を作りきるのではなく，表示できるようになったら`update`に最も基本的な機能を追加し，徐々に動く範囲を増やしていきます．

### カードの定義

まずは表示するカードを定義しましょう．

カスタム型で以下のようにします．

```elm
type Card = Card Suit Rank
```

以下のようにタプルを使っても良いですが，今回はとりあえずカスタム型にしました．

```elm
type alias Card = ( Suit, Rank )
```

スートは，前半で[カスタム型を学んだときの定義](../#列挙するカスタム型)があるのでそれを使います．

Rank型は作っても構わないですが，とりあえずIntとしておきます．

**Cardの定義**
```elm
type Card = Card Suit Rank

type Suit
    = Spade
    | Heart
    | Diamond
    | Club

suitToString : Suit -> String
suitToString suit =
    case suit of
        Spade -> "♠"
        Heart -> "♥"
        Diamond -> "♦"
        Club -> "♣"

type alias Rank = Int
```

### はじめのview

まずは手札が表示できると良いので，`List Card`を表示できるように…
といいたい所ですがここは刻みます．

まずは`type alias Model = Card`として，1枚表示します．HTMLもtext要素だけでいいでしょう．

文字列にするには`suitToString`と`String.fromInt`が使えますね．

```elm
view : Model -> Html Msg
view (Card suit rank) =
      text <| suitToString suit ++ String.fromInt rank
```

ちょっとオシャレに書きました．

`(Card suit rank)`はパターンが1つの場合の分解は引数の位置で行えるのを使います．

左向きのパイプはHtmlの属性等でよく使われます．
今回はtextですが，「右辺の結果」のtextという演出です．

### 虚無のupdate

`main`には`update`が必要なので，以下のように何もしない`update`を作ります．

```elm
type Msg
    = None

update : Msg -> Model -> Model
update msg model =
    model
```

`Msg`は未定なので`None`という値のみ，`update`は常に元のモデルを返す更新しないものをとします．

### Modelの初期値

`main`には`init`が必要なので，以下のように好きなカード1枚を初期値にします．

```elm
initialModel : Model
initialModel = Card Spade 1
```

後はmoduleとimport，`main`をサンプルと同じように定義すれば，コンパイルは通るはずです．

:::details[完成品]

先頭に`main`を置いていますが，Model-View-Updateがどの関数と対応しているのか，プログラムの概要を忘れた際に便利だからです（普段はimportなどと共に読み飛ばします）．

また，役割ごとに関数をまとめておくとコードが増えたときに便利です．
解説し忘れましたが，`--`でコメントが書けます（行中に書くと移行がコメント）．

```elm
module Main exposing (main)

import Browser
import Html exposing (Html, text)



main =
    Browser.sandbox
        { init = initialModel
        , view = view
        , update = update
        }



-----------
-- MODEL --
-----------

type alias Model = Card

type Card = Card Suit Rank

type Suit
    = Spade
    | Heart
    | Diamond
    | Club

suitToString suit =
    case suit of
        Spade -> "♠"
        Heart -> "♥"
        Diamond -> "♦"
        Club -> "♣"

type alias Rank = Int

initialModel : Model
initialModel = Card Spade 1



------------
-- UPDATE --
------------

type Msg
    = None

update : Msg -> Model -> Model
update msg model =
    model



----------
-- VIEW --
----------

view : Model -> Html Msg
view (Card suit rank) =
      text <| suitToString suit ++ String.fromInt rank
```
:::

### 5枚表示

ここまで表示できるようになったら，表示枚数を5枚に変更します．

以下の手順でやってみましょう．

1. 今までの1枚を表示する`view`関数は再利用できるので`cardView : Card -> Html Msg`に改名
2. `Model`を`{ hands : List Card }`に変更
3. `{ hands : List Card }`が引数にとる
新しい`view : Model -> Html Msg`を作成
4. とりさんの開発の様子を細部まで再現するために，やり切った顔でCOMPILEを押してエラーを出す
5. エラーメッセージを読み，「ご指摘の通りだよ」と言って直す

:::spoiler[3で詰まったときのヒント]
5枚もHtmlに変換するのは大変と思うかもしれませんが，1枚変換する関数は既にあります．
そして`List`にはまとめて変換するのに丁度良い関数があります．

変換後の型が`List`で，1つのHtmlになっていませんが，Htmlの各要素は子要素を持てます．
:::

:::spoiler[実装例]
```elm
module Main exposing (main)

import Browser
import Html exposing (Html, div, text)


main =
    Browser.sandbox
        { init = initialModel
        , view = view
        , update = update
        }



-----------
-- MODEL --
-----------

type alias Model =
    { hands : List Card
    }

type Card = Card Suit Rank

type Suit
    = Spade
    | Heart
    | Diamond
    | Club

suitToString suit =
    case suit of
        Spade -> "♠"
        Heart -> "♥"
        Diamond -> "♦"
        Club -> "♣"

type alias Rank = Int

initialModel : Model
initialModel = { hands = List.repeat 5 (Card Spade 1) }



------------
-- UPDATE --
------------

type Msg
    = None

update : Msg -> Model -> Model
update msg model =
    model



----------
-- VIEW --
----------

view : Model -> Html Msg
view { hands } =
    hands
        |> List.map cardView
        |> div []

cardView : Card -> Html Msg
cardView (Card suit rank) =
    text <| suitToString suit ++ String.fromInt rank
```
:::



## 開発ループを回す

これで出発点ができました．SAVEを押してリンクをツイートしたり，コードのバックアップをとるのに良いタイミングです．

ここからは「コード変更→動作確認」を繰り返して開発します．

- 手札のカードを捨てる
- 手札の見た目を改善
- 山札の作成
- 手札に役が成立しているか判定

ここから手分けして実装をはじめられるくらいの良い出発点ですが，勉強会なので1つずつ順番にやっていきます．



## カードを捨てる

カードを捨てられるようにしましょう．

今回は選んで一括で捨てられるように，選択する，捨てるの2メッセージにします．

### チェックボックスの表示

HTMLには[チェックボックス](https://developer.mozilla.org/ja/docs/Web/HTML/Reference/Elements/input/checkbox)という丁度良いUIがあります．データの送信はしないので`<form>`は使わず，`<input>`と`<label>`で良いでしょう．

```html
<label>
    <input type="checkbox" />
    ♠1
</label>
```

`<input>`要素だけでチェックボックスにはなりますが，`<label>`で囲んだ部分がクリックに反応するようになります．

上記のようなHTMLを手札毎に作れば良いわけです．

Elmにも[`Html.input`](https://package.elm-lang.org/packages/elm/html/1.0.1/Html#input)と[`Html.label`](https://package.elm-lang.org/packages/elm/html/1.0.1/Html#label)があるので，それで動作を確かめます．

複数あっても分かりづらいので，一時的に`view`を書き換えます．

```elm
import Html exposing (..)
import Html.Attributes as Attr

...

view : Model -> Html Msg
view { hands } =
-- hands
--     |> List.map cardView
--     |> div []
--
    label []
        [ input [ Attr.type_ "checkbox" ] []
        , text "♠1"
        ]
```

`type`はキーワードなので，[`Html.Attributes.type_`](https://package.elm-lang.org/packages/elm/html/1.0.1/Html-Attributes#type_)とアンダースコアが付きます．

それっぽいUIが出ることを確認したら，このコードを本来のカードの可視化部分である`cardView`に組み込んで，`view`は戻します．

```elm
view : Model -> Html Msg
view { hands } =
    hands
        |> List.map cardView
        |> div []

cardView : Card -> Html Msg
cardView (Card suit rank) =
    let
        str = suitToString suit ++ String.fromInt rank
    in
        label []
            [ input [ Attr.type_ "checkbox" ] []
            , text str
            ]
```

文字列部分に`str`と名前を付けてletでくっ付ければOKです．

### メッセージの作成

見た目はできましたが，このままではElm側でどのカードがチェックされたか分からないので，メッセージを送るようにしましょう．

`Html.Events`の[`onCheck : (Bool -> msg) -> Attribute msg`](https://package.elm-lang.org/packages/elm/html/1.0.1/Html-Events#onCheck)という関数があるのでこれを使います．チェックボックスの状態が変化するときにメッセージを送るやつです．

**Eventの送り方に悩んだらサンプルのonClickを思い出す**
```elm
button [ onClick Increment ] [ text "+1" ]
```

`onClick : msg -> Html.Attribute msg`と同様に属性を作るのですが，こちらは引数に`Bool -> msg`を要求します．チェックが入っているかを`Bool`で受け取って`msg`を返す関数（を受け取って属性を返す関数）です．

送るメッセージは色々考えられますが，今回はn枚目のカードの選択/非選択を設定する，`Select Int Bool`というメッセージを追加します．`Select 0 True`であれば0枚目を選択状態にするメッセージです．

```elm
type Msg
    = Select Int Bool
```

属性は`onCheck <| Select n`と書けます．カスタム型を定義したときに`Select : Int -> Bool -> Msg`という関数が自動で生えたからです．それを`Select n : Bool -> Msg`で部分適用風味に書いています．（慣れない内は`onCheck <| \check -> Select n check`と書いても良いです）

さて，属性は書けるのですがそのまま組込むと…

```elm
cardView : Card -> Html Msg
cardView (Card suit rank) =
    let
        str = suitToString suit ++ String.fromInt rank
    in
        label []
            [ input
                [ Attr.type_ "checkbox"
                , onCheck <| Select n  -- nって何？
                ] []
            , text str
            ]
```

現在の`cardView`では何枚目の手札か分からないので，nが参照できません．

引数を増やします．

```elm
cardView : Int -> Card -> Html Msg
cardView n (Card suit rank) =  -- 第1引数に何枚目のカードかを追加
    let
        str = suitToString suit ++ String.fromInt rank
    in
        label []
            [ input
                [ Attr.type_ "checkbox"
                , onCheck <| Select n
                ] []
            , text str
            ]
```

第1引数に枚数の情報を入れたのは，理由があります．
`view`で使っている`List.map`にはバリエーションがあって，[`List.indexedMap`](https://package.elm-lang.org/packages/elm/core/latest/List#indexedMap)が，リストの何番目の要素かという情報を変換に使えて，今回の用途にマッチします．`indexedMap`がインデックスを第1引数と想定しているので，つなげやすいように合せたのです．

型を比較すると分かりやすいでしょう．

```
indexedMap : (Int -> a -> b) -> List a -> List b
map : (a -> b) -> List a -> List b
```

`map`は`map (\a -> b) list`のように利用し，`indexedMap`は`indexedMap (\idx a -> b) list`のように利用します．

`view`には綺麗にハマります．

```elm
view : Model -> Html Msg
view { hands } =
    hands
        |> List.indexedMap cardView
        |> div []
```

コンパイル出来たらEllieのDEBUGを使って，メッセージが正しく送られているか確認しましょう．

### Modelの更新

Msgは送られているので，Modelに反映しましょう．

シンプルに`selected : List Bool`に選択状態を保持するようにします．ついでに確定後の見た目に反映させるための`discarded : List Bool`も加えておきましょう．

```elm
type alias Model =
    { hands : List Card
    , selected : List Bool
    , discarded : List Bool
    }

...

initialModel : Model
initialModel =
    { hands = List.repeat 5 (Card Spade 1)
    , selected = List.repeat 5 False
    , discarded = List.repeat 5 False
    }
```

`Msg`は選択確定用に`Discard`を追加し，各分岐を埋めます．

```elm
type Msg
    = Select Int Bool
    | Discard

update : Msg -> Model -> Model
update msg model =
    case msg of
        Select n value ->
            ｛n番目のselectedを更新したmodel｝
        Discard ->
            ｛selectedをdiscardedに反映したmodel｝
```

selectedをdiscardedに反映するのは簡単なのでこちらから．

レコードの一部を変更するには[レコード更新式](../#レコード更新式-式)を使います．`model`の`discarded`を`model.selected`にするので`{ model | discarded = model.selected }`です．

n番目のselectedの更新も，レコード更新式の部分は同じです．こういう時はletを使って固まっている所から書きます．

```elm
Select n value ->
    let
        newSelected = ...
    in
        { model | selected = newSelected }
```

これで`model`の`selected`を`newSelected`にすることはできたので，改めて`...`部分を考えます．`model.selected : List Bool`のn番目を`value`で置き換えられればゴールです．

再帰関数を書くという解法もありますが，ここでは`List.indexedMap`を使い，`model.selected`を`n`番目のときだけ`value`にし，他を素通ししましょう．

```elm
newSelected =
    model.selected
        |> List.indexedMap (\idx a -> if idx == n then value else a)
```

リストのn番目を上書きする方法は，`update`に記述するにはやや詳細すぎるので，別の関数に切り出しておきます．概要と詳細を混ぜて書かないこと，粒度を合せるのは，Elmに限らずコードを書く上で大事です．

```elm
listUpdateAt : Int -> a -> List a -> List a
listUpdateAt n value list =
    list
        |> List.indexedMap (\idx a -> if idx == n then value else a)
```

（実は最後の引数`list`は式変形で取り除けるのですが，しばらくこのスタイルにします）

### 捨てたカード（仮）の表示

最後に，捨てたカード（仮）と確定ボタンを表示するように`viwe`を書き換えます．

捨てたカードを`List`から削除せずにフラグを追加した理由はいくつかあります．

- 最終的には「捨てる」というより「引き直す」処理で，そちらはまだ未実装
- 未完成でも動く様子が見れた方がモチベーションが続く
- 捨てなかったカードの位置は維持したい

というわけで，捨てたことにした表示と捨て札確定ボタンを付けます．
捨てたカードは，暫定的に「すてた」という表示にします．

「すてた」の分岐を入れる箇所はいくつか候補がありますが，仮置きなので影響の少ないところを改造します．`cardView`のカードを受け取る箇所を，カードと捨てたかどうかの組を受け取るようにします．

…ところで，チェックボックスは選択されているかどうかを属性で持つ，ということを思い出しました．これも放り込むことにします．カード，選択されているか，捨てたかどうか，の3つ組です．（3要素なのでギリギリ許される）

```elm
cardView : Int -> ( Card, Bool, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected, discarded ) =
    let
        str =
            if discarded then  -- 捨てたかどうか
                "すてた"
            else
                suitToString suit ++ String.fromInt rank
    in
        label []
            [ input
                [ Attr.type_ "checkbox"
                , Attr.checked selected  -- 選択中かどうか
                , onCheck <| Select n
                ] []
            , text str
            ]
```

`view`の`indexedMap`には`List Card`の代わりに`List ( Card, Bool, Bool )`を渡す必要があります．

複数のリストの同じインデックスの要素をまとめてる処理は，`List.map`のバリエーションである，[`map3 : (a -> b -> c -> result) -> List a -> List b -> List c -> List result`](https://package.elm-lang.org/packages/elm/core/latest/List#map3)が使えます．3つのリストのそれぞれの要素から新しい要素を作る関数，を引数に取ります．ここに`\a b c -> ( a, b, c )`を渡せば3つのリストを3タプルのリストにできるというわけです．要素数が合わない場合は最も少ないものに合せられます．ちなみに`map5`まであります．

後で消すかもしれませんが，3タプルのリストをつくる部分は独立しているので，`zip3`関数として切り出します．

捨て札確定ボタンも配置して，`view`は以下のようになります．

```elm
view : Model -> Html Msg
view { hands, selected, discarded } =
    let
        cards =
            zip3 hands selected discarded
                |> List.indexedMap cardView
                |> div []
    in
        div []
            [ cards
            , button [ onClick Discard ] [ text "すてる" ]
            ]

cardView : Int -> ( Card, Bool, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected, discarded ) =
    let
        str =
            if discarded then
                "すてた"
            else
                suitToString suit ++ String.fromInt rank
    in
        label []
            [ input
                [ Attr.type_ "checkbox"
                , Attr.checked selected
                , onCheck <| Select n
                ] []
            , text str
            ]

zip3 : List a -> List b -> List c -> List ( a, b, c )
zip3 listA listB listC =
    List.map3 (\a b c -> ( a, b, c )) listA listB listC
```

:::details[コード全体]
```elm
module Main exposing (main)

import Browser
import Html exposing (..)
import Html.Attributes as Attr
import Html.Events exposing (onCheck, onClick)


main =
    Browser.sandbox
        { init = initialModel
        , view = view
        , update = update
        }



-----------
-- MODEL --
-----------

type alias Model =
    { hands : List Card
    , selected : List Bool  -- 捨て札として選択中
    , discarded : List Bool  -- 捨てた（仮置き）
    }

type Card = Card Suit Rank

type Suit
    = Spade
    | Heart
    | Diamond
    | Club

suitToString suit =
    case suit of
        Spade -> "♠"
        Heart -> "♥"
        Diamond -> "♦"
        Club -> "♣"

type alias Rank = Int

initialModel : Model
initialModel =
    { hands = List.repeat 5 (Card Spade 1)
    , selected = List.repeat 5 False
    , discarded = List.repeat 5 False
    }



------------
-- UPDATE --
------------

type Msg
    = Select Int Bool
    | Discard

update : Msg -> Model -> Model
update msg model =
    case msg of
        Select n value ->
            let
                newSelected = 
                    model.selected
                        |> listUpdateAt n value
            in
                { model | selected = newSelected }
        Discard ->
            { model | discarded = model.selected }

listUpdateAt : Int -> a -> List a -> List a
listUpdateAt n value list =
    list
        |> List.indexedMap (\idx a -> if idx == n then value else a)



----------
-- VIEW --
----------

view : Model -> Html Msg
view { hands, selected, discarded } =
    let
        cards =
            zip3 hands selected discarded
                |> List.indexedMap cardView
                |> div []
    in
        div []
            [ cards
            , button [ onClick Discard ] [ text "すてる" ]
            ]

cardView : Int -> ( Card, Bool, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected, discarded ) =
    let
        str =
            if discarded then
                "すてた"
            else
                suitToString suit ++ String.fromInt rank
    in
        label []
            [ input
                [ Attr.type_ "checkbox"
                , Attr.checked selected
                , onCheck <| Select n
                ] []
            , text str
            ]

zip3 : List a -> List b -> List c -> List ( a, b, c )
zip3 listA listB listC =
    List.map3 (\a b c -> ( a, b, c )) listA listB listC
```
:::

:::coffee-break[リスティングとメッセージ]
Elmでリストから要素を指定するメッセージを送る方法はいくつかあります．いくつかあるということは，それぞれメリット/デメリットがあるということです．

今回は位置も欲しいので，ナイーブにリストのインデックスを使いました．この方法は`update`だけを見ると，インデックスの意味が分かりづらかったり，他のインデックスと取り違えてもコンパイラは指摘してくれない，などの課題があります．

他のメッセージの作り方としては[ababup1192さんの記事](https://qiita.com/ababup1192/items/4d1537ed0bdc34c8415d)のような要素を送る方法があります．この方法なら，メッセージの意味は明快ですし，同じ型でなければコンパイル時に見つかります．

関数型らしい方法としては，現在のリストの特定の要素を編集するためのコンテキストを丸ごとクロージャにする，という過激な方法も考えられます．実装は置きますが，難しいので雰囲気だけわかれば大丈夫です．

```elm
type Edit a  -- ある箇所の編集方法の型
  = Replace a  -- 別の要素に置き換える
  | Delete  -- その要素を取り除く

type alias Context a =  -- 編集コンテキスト型
  Edit a -> List a  -- 編集方法を指定してリストを構築できる

withContexts : List a -> List ( a, Context a ) -- 編集コンテキストを作る
withContexts list =
  let
    go before rest =
      case rest of
        [] -> []
        x :: after ->
          let
            editor r =
              List.reverse before ++ (
                case r of
                  Replace v -> v :: after
                  Delete -> after
              )
          in
            ( x, editor ) :: go (x :: before) after
  in
    go [] list
```

このようにすると，以下のような編集コンテキストを作れます．

```
withContexts [A, B, C, D] =
  [ ( A, \r -> [] ++ r' ++ [B, C, D] )
  , ( B, \r -> [A] ++  r'  ++ [C, D] )
  , ( C, \r -> [A, B] ++  r'  ++ [D] )
  , ( D, \r -> [A, B, C] ++ r' ++ [] ) 
  ]
```

ここで`r'`は`r`が`Replace R`ととき`[R]`，`Delete`のとき`[]`です．

編集コンテキストを送れば，受け取った側はもう編集後のリストを得ることしかできないので，何も曖昧さはありません…が，Elm的な単純さ失われていますし，この方法が本当に必要になったら恐らくそのアプリはTEAの想定用途外です…
:::



## 手札の見た目を改善

動くようにはなってきましたが，いかんせん見た目がショボいです．

ElmはHTMLとCSSで簡単に見た目を整えられるので，活かしていきましょう．
HTML/CSSでのデザインはネット上に資産が多く，AIの回答精度も高いです．
画像はGIFを使えば簡易アニメーション，SVGを使えばElmから細かな制御が可能です．

今回はHTMLをCSSで装飾します．それでも簡易な3Dやアニメーションは付けられます．

### 枠をつける

とりあえず見栄えのために枠を付けましょう．

HTMLの見栄えを整えるにはCSSが便利です．
この入門ではCSSの細かい機能は解説しませんが，構造と名称がわからないと口頭での解説も難しいため，それだけ触れておきましょう．

**CSSの基本的な構造**
```
<セレクタ> {
    <プロパティ1>: <値1>;
    <プロパティ2>: <値2>;
    ...  
}
<他のセレクタ> {
    ...  
}
...
```

- {セレクタ/selector}: スタイルを適用するHTML要素 （タグ，クラスなど）
- {プロパティ/property}: 設定項目 （要素の大きさ，文字の色など）
- {値/value}: 設定値（18px，"Meiryo"など）

早くアプリを映えさせたいので，習うより慣れましょう．
今回は最も汎用的なクラスをベースにしたセレクタで指定します．

まずはカードの見た目を作るのでcardというクラスの見た目を書きます．

**カードのベースとなる枠**  
```css
.card {
    /* 形状指定可能に */
    display: block;
    /* 形状 */
    width: 84px;
    height: 119px;
    /* 色 */
    background-color: white;
    border: 1px solid black;
}
```

カードの元となる四角い枠を表したものです．
これをEllieの左下のHTMLのstyleタグの中にコピーして使うのですが，コンパイルしてもまだ反映されません．

ドットからはじまるセレクタはclass属性で指定するもので，class="card"という属性をHTML側で付けてやる必要があります．

というわけで，Elm側も変更します．
`label`に"card"というclassの属性を付けましょう．

```elm
cardView : Int -> ( Card, Bool, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected, discarded ) =
    let
        str =
            if discarded then
                "すてた"
            else
                suitToString suit ++ String.fromInt rank
    in
        label [ Attr.class "card" ]  -- ここ
            [ input
                [ Attr.type_ "checkbox"
                , Attr.checked selected
                , onCheck <| Select n
                ] []
            , text str
            ]
```

コンパイルすれば縦に並んだ枠の中にチェックボックスが入っているハズです．

このままじゃショボいので，ありったけ飾り付けていきましょう．
例えば，`border-radius: 8px;`を追加したら枠の角が丸まります．

さらに「チェックボックス」のチェック部分を消し，代わりに「選択されているカード」の背景色を変えます．

```css
.card {
    /* 形状指定可能に */
    display: block;
    /* 形状 */
    width: 89px;
    height: 119px;
    border-radius: 8px;
    /* 色 */
    background-color: white;
    border: 1px solid black;
    /* 文字を選択しないように */
    user-select: none;
}
.card input[type="checkbox"] {
    /* chekbox本体を消す */
    display: none;
}
.card:has(input:checked) {
    /* 選択中の色 */
    background-color: lightgray;
}
```

追加された2つのセレクタがそれぞれ対応します．`.card input[type="checkbox"]`は「cardクラスの子孫で，属性にtype="checkbox"をもつinput要素」を，`.card:has(input:checked)`は「checkedなinputを持つ要素cardクラス」をそれぞれ指定しています．

Mozillaが[セレクタの入門ページ](https://developer.mozilla.org/ja/docs/Learn_web_development/Core/Styling_basics/Basic_selectors)を日本語で出しているので
，詳しく知りたい方は参照してください．

さて，上記をコピーするとどうでしょうか．ちょっと見栄えがして来たでしょう？

中の呪文を作るときはLLMに聞くのが早いです．
目印になりそうな箇所にclass属性で名前を付けて，コンパイルして，開発者モードでHTMLをコピーしたら，「checkboxが選択中のときcardを暗くするcssを出して」と言えば恐らく出てきます．

### 横に並べ直す

これもCSSでやるのですが，歴史的経緯でいくつも方法があります．
縦横に並べるには[Flexbox](https://developer.mozilla.org/ja/docs/Web/CSS/Guides/Flexible_box_layout/Basic_concepts)が便利なので今回はそれでやりましょう．

並べるには入れ物の役割が必要なので，`card`をまとめる`div`に"card-list"と付けましょう．

```elm
view : Model -> Html Msg
view { hands, selected, discarded } =
    let
        cards =
            zip3 hands selected discarded
                |> List.indexedMap cardView  -- divを外した
    in
        div []
            [ div [ Attr.class "card-list" ] cards  -- ここに移動
            , button [ onClick Discard ] [ text "すてる" ]
            ]
```

class属性を付けたかったので，見易いように`cards`を`List (Html Msg)`にしました．

CSSにflexboxの横並びを追加します．

```css
.card-list {
    /* 入れ物にする */
    display: flex;
    /* 要素ごとの隙間 */
    gap: 10px;
}
.card {
    ...
    flex-shrink: 0; /* 自動で縮まないように */
}
```

styleタグに書き加えてCOMPILEしましょう．

### スートとランクを中央に重ねる

中央に大きなスートを薄く描いて，その上にランクを重ねたらもっと見栄えがしそうです．

まずはCSSから選択できるようにスートとランクを別の要素にしてclassを付けます．以下のようなHTMLを作ります．

```html
<label class="card">
    <input ... />
    <div class ="card-center">
        <span class="suit"><span class="spade">♠</span></span>
        <span class="rank">1</span>
    </div>
</label>
```

spanはインラインの汎用タグです．divに似ていますがブロックではないです．
文中に置けるような，しかし区別はしたい範囲がspanです．divとの使い分けは，今回は絵を描いているだけなのでそんなに気にしなくても良いです．

具体的なスートもclassにしましたが，これは♥♦は赤色にするためです．

```elm
cardView : Int -> ( Card, Bool, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected, discarded ) =
    let
        center =
            if discarded then
                [ span [] [ text <| "すてた" ] ]
            else
                [ span [ Attr.class "suit" ]  -- class属性をつける
                    [ span [ Attr.class <| suitToClass suit ] [ text <| suitToString suit ]
                    ]
                , span [ Attr.class "rank" ] [ text <| String.fromInt rank ]
                ]
    in
        label [ Attr.class "card" ]
            [ input
                [ Attr.type_ "checkbox"
                , Attr.checked selected
                , onCheck <| Select n
                ] []
            , div [ Attr.class "card-center" ] center
            ]

suitToClass suit =  -- Suitを対応するclass名に変換
    case suit of
        Spade -> "spade"
        Heart -> "heart"
        Diamond -> "diamond"
        Club -> "club"
```

span要素は対応するHtml.spanを使うだけで今まで通りです．

`suitToClass`はSuitを対応するclass名に変換します．（`Model`の仲間か`view`の仲間か迷いますが，`view`固有の概念なので近くに置きました．）

後は飾り付けです．CSSは今回入れ子表記（「○○の子孫の～」に対応）で書いてみました．

```CSS
.card {
    ...
    /* 子要素の基準位置 */
    position: relative;
}
.card-center {
    /* 中央に */
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    display: flex;
    justify-content: center;
    align-items: center;
    /* フォント */
    font-family: "Times New Roman";

    .suit {
        font-size: 100px;
        transform: translate( 0, -5%);
        /* スートの色 */
        .spade, .club {
            color: darkgray;
        }
        .heart, .diamond {
            color: lightcoral;
        }
    }

    .rank {
        position: absolute;
        font-size: 60px;
    }
}
```

色味を確認するために，`[ Card Spade 1, Card Heart 2, Card Diamond 3, Card Club 4, Card Spade 5 ]`などを使って見てください．文字を並べただけの見た目からはずいぶん良くなったのではないでしょうか．

### カードめくりアニメーション

カードをめくるアニメーションがあったらちょっとかっこいいですよね．
ちょっとした3DアニメーションならCSSだけで可能です．

```css
@keyframes flipAnimation {
      from { transform: rotateY(180deg); }
      to   { transform: rotateY(  0deg); }
}
.card {
    ...
    /* 3Dアニメーション */
    transform-style: preserve-3d;
    transform: rotateY(180deg);
    animation: flipAnimation 600ms ease forwards;
}
.card-center {
    /* 裏面の描画をしない */
    backface-visibility: hidden;
}
```

詳しくは説明しませんが，`@keyframe`で変化させたいプロパティの始点と終点に名前をつけ，`animation`プロパティでその名前を指定して適用します．時間や緩急，繰り返しなども簡単です．

これだけで動くはずです．

ついでに，皆さん大好きな時間差も入れましょう．

```css
.card:nth-child(1) { animation-delay:  400ms; }
.card:nth-child(2) { animation-delay:  600ms; }
.card:nth-child(3) { animation-delay:  800ms; }
.card:nth-child(4) { animation-delay: 1000ms; }
.card:nth-child(5) { animation-delay: 1200ms; }
```

`nth-child`はn番目の子要素であるときにそれを指定できます．
nを束縛できないので，地道に5枚それぞれ指定して，アニメーションの開始時間を遅らせています．

かなりいい感じになってきましたね．
フォントやアニメーションの微調整も楽しいですが，無限にこだわれる箇所なので，そろそろelmプログラミングに戻りましょう．

:::details[カードめくりアニメーションまでのコード]
```elm
module Main exposing (main)

import Browser
import Html exposing (..)
import Html.Attributes as Attr
import Html.Events exposing (onCheck, onClick)


main =
    Browser.sandbox
        { init = initialModel
        , view = view
        , update = update
        }



-----------
-- MODEL --
-----------

type alias Model =
    { hands : List Card
    , selected : List Bool  -- 捨て札として選択中
    , discarded : List Bool  -- 捨てた（仮置き）
    }

type Card = Card Suit Rank

type Suit
    = Spade
    | Heart
    | Diamond
    | Club

suitToString suit =
    case suit of
        Spade -> "♠"
        Heart -> "♥"
        Diamond -> "♦"
        Club -> "♣"

type alias Rank = Int

initialModel : Model
initialModel =
    { hands = [ Card Spade 1, Card Heart 2, Card Diamond 3, Card Club 4, Card Spade 5 ]
    , selected = List.repeat 5 False
    , discarded = List.repeat 5 False
    }



------------
-- UPDATE --
------------

type Msg
    = Select Int Bool
    | Discard

update : Msg -> Model -> Model
update msg model =
    case msg of
        Select n value ->
            let
                newSelected = 
                    model.selected
                        |> listUpdateAt n value
            in
                { model | selected = newSelected }
        Discard ->
            { model | discarded = model.selected }

listUpdateAt : Int -> a -> List a -> List a
listUpdateAt n value list =
    list
        |> List.indexedMap (\idx a -> if idx == n then value else a)



----------
-- VIEW --
----------

view : Model -> Html Msg
view { hands, selected, discarded } =
    let
        cards =
            zip3 hands selected discarded
                |> List.indexedMap cardView
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , button [ onClick Discard ] [ text "すてる" ]
            ]

cardView : Int -> ( Card, Bool, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected, discarded ) =
    let
        center =
            if discarded then
                [ span [] [ text <| "すてた" ] ]
            else
                [ span [ Attr.class "suit" ]
                    [ span [ Attr.class <| suitToClass suit ] [ text <| suitToString suit ]
                    ]
                , span [ Attr.class "rank" ] [ text <| String.fromInt rank ]
                ]
    in
        label [ Attr.class "card" ]
            [ input
                [ Attr.type_ "checkbox"
                , Attr.checked selected
                , onCheck <| Select n
                ] []
            , div [ Attr.class "card-center" ] center
            ]

suitToClass suit =
    case suit of
        Spade -> "spade"
        Heart -> "heart"
        Diamond -> "diamond"
        Club -> "club"

zip3 : List a -> List b -> List c -> List ( a, b, c )
zip3 listA listB listC =
    List.map3 (\a b c -> ( a, b, c )) listA listB listC
```

```css
@keyframes flipAnimation {
      from { transform: rotateY(180deg); }
      to   { transform: rotateY(  0deg); }
}
.card-list {
    /* 入れ物にする */
    display: flex;
    /* 要素ごとの隙間 */
    gap: 10px;
}
.card {
    /* 形状指定可能に */
    display: block;
    /* 形状 */
    width: 89px;
    height: 119px;
    border-radius: 8px;
    /* 色 */
    background-color: white;
    border: 1px solid black;
    /* 子要素の基準位置 */
    position: relative;
    /* 文字を選択しないように */
    user-select: none;
    /* 自動で縮むのを防止 */
    flex-shrink: 0;
    /* 3Dアニメーション */
      transform-style: preserve-3d;
    transform: rotateY(180deg);  /* 基本裏向き*/
    animation: flipAnimation 600ms ease forwards;

    /* 中のchekbox */
    input[type="checkbox"] {
        /* chekbox本体を消す */
        display: none;
    }
}
.card-center {
    /* 中央に */
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    display: flex;
    justify-content: center;
    align-items: center;
    /* フォント */
    font-family: "Times New Roman";
    /* 裏面の描画をしない */
    backface-visibility: hidden;

    .suit {
        font-size: 100px;
        transform: translate( 0, -5%);
        /* 色 */
        .spade, .club {
            color: darkgray;
        }
        .heart, .diamond {
            color: lightcoral;
        }
    }

    .rank {
        position: absolute;
        font-size: 60px;
    }
}
.card:has(input:checked) {
    /* 選択中の色 */
    background-color: lightgray;
}
.card:nth-child(1) { animation-delay:  400ms; }
.card:nth-child(2) { animation-delay:  600ms; }
.card:nth-child(3) { animation-delay:  800ms; }
.card:nth-child(4) { animation-delay: 1000ms; }
.card:nth-child(5) { animation-delay: 1200ms; }
```
:::

:::note[Htmlのスタイル指定]
Htmlにスタイルを指定する方法には，これまでやったCSSの他にもうひとつ，
直接style属性を付けるものがあります．
コード上で直接`Attribute.style "background-color" "red"`のような属性を書けば，
それがHTMLに反映されるため，CSSに依らずにスタイルを指定できます．

この方法はElmから直接操作できるため柔軟な指定が可能な一方，
制御するためのコードが煩雑になりがちです．
基本的には，CSSにした方が整理されたコードを書きやすいでしょう．

指定するスタイルが少なかったり，別にCSSファイルを作りたくないような場合は，直接のスタイル指定の方が快適かもしれません．
:::

## カードを引き直す

「すてた」という表記ができたので，その箇所を引き直します．

### 山札を実装する

引き直すためには山札が必要なので，最低限の実装をします．

山札は，手札と同じゲームの状態なので，`Model`に追加します．

山札は表示しないので今回は`view`から改造しません（開発用のviewを一時的に実装する手もアリですが）

```
type alias Model =
    { deck : List Card  -- 山札
    , hands : List Card
    , selected : List Bool
    , discarded : List Bool
    }

...

initialModel : Model
initialModel =
    { deck = [(Card Heart 1), (Card Heart 2), (Card Heart 3), (Card Heart 4), (Card Heart 5)]
    , hands = [(Card Spade 1), (Card Spade 2), (Card Spade 3), (Card Spade 4), (Card Spade 5)]
    , selected = List.repeat 5 False
    , discarded = List.repeat 5 False
    }
```

引き直したカードがわかりやすいように，手札と山札で異なる色のものにします．

### 引き直す

selectedな手札をdiscardedにする代わりにdeckから補充します．これは`update`への変更です．

`Msg`が`Discard`のときに`hands`と`deck`を更新するのですから，着地点はこんなイメージです．

```elm
update : Msg -> Model -> Model
update msg model =
    ...
        Discard ->
            let
                newHands = ...
                newDeck = ...
            in
                { model | hands = newHands, deck = newDeck }
```

`selected`の箇所を入れ替えた`newHands`と，引いた分減らした`newDeck`に更新するということです．

簡単にやるには`hands`を`selected`でフィルターしてしまうのが思いつきます．

```elm
update : Msg -> Model -> Model
update msg model =
    ...
        Discard ->
            let
                keeps =  -- 残す手札
                    zip2 model.hands model.selected  -- ( ♠1, True ) のような要素
                        |> List.filter (\( _, selected ) -> not selected)  -- 選択されていないものを残す
                        |> List.map (\( card, _ ) -> card)  -- 不要なselectを除去
                
                drawNum = 5 - List.length keeps  -- 引く枚数

                newHands =
                    keeps ++ (model.deck |> List.take drawNum)  -- すてた数だけ追加

                newDeck =
                    model.deck |> List.drop drawNum -- 引いた分減らす
            in
                { model | hands = newHands, deck = newDeck }
...

zip2 : List a -> List b -> List ( a, b )
zip2 =
  List.map2 Tuple.pair  -- \a b -> ( a, b ) と同じだが公式が提供しているので使う
```

`List`の先頭数枚の取得や，その残りは`List.take`，`List.drop`でできるため，残すカード(keeps)を最初に求めます．
`hands`と`selected`で同じインデックスの要素が対応しているため，`zip2`関数で`List ( Card, Bool )`にしてから，`List.filter`で選択されていないものを除き，`List.map`で`List Card`に戻します．

残すカードが決まったら，後は決まった枚数を山札の先頭から手札に補充し，その分山札を減らします．

ここまでで動かすと，捨てるカードの選択が残ることがわかります．`selected`クリアも追加しましょう．
discardedはもはや必要ありません．

```elm
type alias Model =
    { deck : List Card
    , hands : List Card
    , selected : List Bool
    -- , discarded : List Bool
    }

initialModel : Model
initialModel =
    { deck = [(Card Heart 1), (Card Heart 2), (Card Heart 3), (Card Heart 4), (Card Heart 5)]
    , hands = [(Card Spade 1), (Card Spade 2), (Card Spade 3), (Card Spade 4), (Card Spade 5)]
    , selected = List.repeat 5 False
    -- , discarded = List.repeat 5 False
    }

...

update : Msg -> Model -> Model
update msg model =
    ...
        Discard ->
            let
                keeps =
                    zip2 model.hands model.selected
                        |> List.filter (\( _, selected ) -> not selected)
                        |> List.map (\( card, _ ) -> card)
                
                drawNum = 5 - List.length keeps

                newHands =
                    keeps ++ (model.deck |> List.take drawNum)

                newDeck =
                    model.deck |> List.drop drawNum
            in
                -- { model | hands = newHands, deck = newDeck }
                { model | deck = newDeck, hands = newHands, selected = List.repeat 5 False }
```

viewからもdiscardedを取り除き，捨て札（仮）は無くなりました．

```elm
view : Model -> Html Msg
-- view { hands, selected, discarded } =
view { hands, selected } =
    let
        cards =
            -- zip3 hands selected discarded
            zip2 hands selected
                |> List.indexedMap cardView
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , button [ onClick Discard ] [ text "すてる" ]
            ]

-- cardView : Int -> ( Card, Bool, Bool ) -> Html Msg
-- cardView n ( (Card suit rank), selected, discarded ) =
cardView : Int -> ( Card, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected ) =
    let
        center =
            -- if discarded then
            --    [ span [] [ text <| "すてた" ] ]
            -- else
            [ span [ Attr.class "suit" ]
                [ span [ Attr.class <| suitToClass suit ] [ text <| suitToString suit ]
                ]
            , span [ Attr.class "rank" ] [ text <| String.fromInt rank ]
            ]
    in
        label [ Attr.class "card" ]
            [ input
                [ Attr.type_ "checkbox"
                , Attr.checked selected
                , onCheck <| Select n
                ] []
            , div [ Attr.class "card-center" ] center
            ]
```

これで引き直しができました．

残したカードが手札左側に集まってしまうのが気になる人は直してください．
みなさん気になりますよね？はい，演習です．

### 演習 位置を維持した引き直し

カードとそれが引き直し選択されているかの組のリストと，山札を引数に取り，
引き直し後の手札と山札の組を返す関数，  
`draw : List ( Card, Bool ) -> List Card -> ( List Card, List Card )`  
を記述せよ．
ただし，選択されなかったカードのリスト内での位置は変えないものとする．

:::answer[解答例]
```elm
draw : List ( Card, Bool ) -> List Card -> ( List Card, List Card )
draw hands deck =
    drawHelp hands deck []

drawHelp : List ( Card, Bool ) -> List Card -> List Card -> ( List Card, List Card )
drawHelp hands deck result =
    case hands of
        [] ->  -- 処理すべき残り手札無し
            ( result |> List.reverse, deck )

        ( card, False ) :: rest ->  -- この手札は選択されていない
            drawHelp rest deck (card :: result)

        ( _, True ) :: rest ->  -- この手札は選択されている
            drawHelp rest (List.drop 1 deck) (List.take 1 deck ++ result)
```
:::

### 引き直しアニメーション

新しく引いたカードにめくりアニメーションが適用されないことが疑問かもしれません．
これにはVirtual DOMという機能が関係しています．

Elmのプログラムから見ると，view関数で毎回新しいHtmlのノードが生成されるようにみえますが，
毎回全てがブラウザに知らせられるのではありません．
効率化のために，内部で前回のHtmlを保持し，差分の検出が行われます．

この差分検出のために，Cardは中身が変わってもdivは変っていないと判定され，アニメーションしないのです．
divが異なったものになったと明示すればアニメーションは再度行われます．

これを実現するのが，子要素に識別用の文字列を付加する，[Html.Keyed.node](https://package.elm-lang.org/packages/elm/html/1.0.1/Html-Keyed#node)です．

`node : String -> List (Attribute msg) -> List ( String, Html msg ) -> Html msg`という型をもち，いつものHtmlと異なるのは`String`の2箇所です．
1つ目は要素の種類(`div`など)を指定し，後者は子要素とそれを識別する文字列を入れます．

例えば，カードを識別するなら， ~~card-listを`node "div"`として，子要素を`[("♠1", <♠1のCardのHtml>), ...]`とします．~~ それぞれのカードを`Keyed.node "div"`でラップします．（Keyed.nodeは子要素の変更を検知出来ますが，[変更が無くても変更されたと見做すことがある](https://github.com/elm/virtual-dom/blob/master/src/Elm/Kernel/VirtualDom.js#L1042)からです）

```elm
import Html.Keyed as Keyed

...

cardView : Int -> ( Card, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected ) =
    let
        id = String.fromInt n ++ suitToClass suit ++ String.fromInt rank  -- 識別に使う文字列

        center =
            [ span [ Attr.class "suit" ]
                [ span [ Attr.class <| suitToClass suit ] [ text <| suitToString suit ]
                ]
            , span [ Attr.class "rank" ] [ text <| String.fromInt rank ]
            ]

        card =
            ( id  -- 識別に使う文字列
            , label [ Attr.class "card" ]
                [ input
                    [ Attr.type_ "checkbox"
                    , Attr.checked selected
                    , onCheck <| Select n
                    ] []
                , div [ Attr.class "card-center" ] center
                ]
            )
    in
        Keyed.node "div" [ Attr.class "card-slot" ] [ card ]  -- Keyed.nodeでラップ

...
```

階層構造の変更に合せてディレイ用のcssも変更が必要です．

```css
.card-slot:nth-child(1) .card { animation-delay:  400ms; }
.card-slot:nth-child(2) .card { animation-delay:  600ms; }
.card-slot:nth-child(3) .card { animation-delay:  800ms; }
.card-slot:nth-child(4) .card { animation-delay: 1000ms; }
.card-slot:nth-child(5) .card { animation-delay: 1200ms; }
```

[Html.Keyed](https://package.elm-lang.org/packages/elm/html/1.0.1/Html-Keyed)の専用要素が`ul`と`ol`のみであるように，card-listも意味的にはdivよりulが相応しいかもしれません．

ここまでで引き直しは完成です．

現状は，何度も手札を捨てると山札が無くなってしまいますし，なによりシャッフルされていません．
次は山札をシャッフルしましょう．

:::details[引き直しまでのコード]
```elm
module Main exposing (main)

import Browser
import Html exposing (..)
import Html.Attributes as Attr
import Html.Events exposing (onCheck, onClick)
import Html.Keyed as Keyed


main =
    Browser.sandbox
        { init = initialModel
        , view = view
        , update = update
        }



-----------
-- MODEL --
-----------

type alias Model =
    { deck : List Card
    , hands : List Card
    , selected : List Bool
    }

type Card = Card Suit Rank

type Suit
    = Spade
    | Heart
    | Diamond
    | Club

suitToString suit =
    case suit of
        Spade -> "♠"
        Heart -> "♥"
        Diamond -> "♦"
        Club -> "♣"

type alias Rank = Int

initialModel : Model
initialModel =
    { deck = [(Card Heart 1), (Card Heart 2), (Card Heart 3), (Card Heart 4), (Card Heart 5)]
    , hands = [(Card Spade 1), (Card Spade 2), (Card Spade 3), (Card Spade 4), (Card Spade 5)]
    , selected = List.repeat 5 False
    }



------------
-- UPDATE --
------------

type Msg
    = Select Int Bool
    | Discard

update : Msg -> Model -> Model
update msg model =
    case msg of
        Select n value ->
            let
                newSelected = 
                    model.selected
                        |> listUpdateAt n value
            in
                { model | selected = newSelected }

        Discard ->
            let
                ( newHands, newDeck ) = draw (zip2 model.hands model.selected) model.deck
            in
                { model | deck = newDeck, hands = newHands, selected = List.repeat 5 False }

draw : List ( Card, Bool ) -> List Card -> ( List Card, List Card )
draw hands deck =
    drawHelp hands deck []

drawHelp : List ( Card, Bool ) -> List Card -> List Card -> ( List Card, List Card )
drawHelp hands deck result =
    case hands of
        [] ->  -- 処理すべき残り手札無し
            ( result |> List.reverse, deck )

        ( card, False ) :: rest ->  -- この手札は選択されていない
            drawHelp rest deck (card :: result)

        ( _, True ) :: rest ->  -- この手札は選択されている
            drawHelp rest (List.drop 1 deck) (List.take 1 deck ++ result)



----------
-- VIEW --
----------

view : Model -> Html Msg
view { hands, selected } =
    let
        cards =
            zip2 hands selected
                |> List.indexedMap cardView
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , button [ onClick Discard ] [ text "すてる" ]
            ]

cardView : Int -> ( Card, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected ) =
    let
        id = suitToClass suit ++ String.fromInt rank

        center =
            [ span [ Attr.class "suit" ]
                [ span [ Attr.class <| suitToClass suit ] [ text <| suitToString suit ]
                ]
            , span [ Attr.class "rank" ] [ text <| String.fromInt rank ]
            ]

        card = 
            ( id
            , label [ Attr.class "card" ]
                [ input
                    [ Attr.type_ "checkbox"
                    , Attr.checked selected
                    , onCheck <| Select n
                    ] []
                , div [ Attr.class "card-center" ] center
                ]
            )
    in
        Keyed.node "div" [ Attr.class "card-slot" ] [ card ]

suitToClass suit =
    case suit of
        Spade -> "spade"
        Heart -> "heart"
        Diamond -> "diamond"
        Club -> "club"



-------------
-- UTILITY --
-------------

listUpdateAt : Int -> a -> List a -> List a
listUpdateAt n value list =
    list
        |> List.indexedMap (\idx a -> if idx == n then value else a)

zip2 : List a -> List b -> List ( a, b )
zip2 =
    List.map2 Tuple.pair

zip3 : List a -> List b -> List c -> List ( a, b, c )
zip3 =
    List.map3 (\a b c -> ( a, b, c ))
```
:::



## 山札をシャッフルする

山札のシャッフルのために乱数を扱います．

Elmで乱数を扱う方法は大きく分けて3つあります．

1. Elm内で自分で生成
2. [Random](https://package.elm-lang.org/packages/elm/random/latest/Random)モジュールを利用してフレームワークと連携
3. JavaScriptで生成したものをportsで受け渡し

2, 3は`Browser.sandbox`では使えません．

正攻法は2ですが，理解を深めるためにあえて1からやっていきましょう！

乱数といっても，{決定論的/deterministic}な演算で真のランダムを得ることはもちろん出来ません．
今回はいい感じにランダムっぽい数値を作り出せる擬似乱数を作ります．
毎回「疑似」とつけるのは面倒なので，以降ただ「乱数」と呼びます．

### Xorshift

擬似乱数の実装として，実装が極めて単純で，その割に性能が良いことで有名な[Xorshift](https://www.jstatsoft.org/v08/i14/paper)を使います．

以下のコードで動作確認出来ます．

**XorshiftのElm実装**  
```elm
module Main exposing (main)

import Bitwise
import Browser
import Html exposing (..)
import Html.Attributes as Attr
import Html.Events exposing (onInput, onClick)



next : Int -> Int
next x =
    let
      y = x |> Bitwise.shiftLeftBy 13 |> Bitwise.xor x
      z = y |> Bitwise.shiftRightBy 17 |> Bitwise.xor y
    in
      z |> Bitwise.shiftLeftBy 5 |> Bitwise.xor z



main : Program () Model Msg
main =
    Browser.sandbox
        { init = 0
        , view = view
        , update = update
        }

type alias Model = Int

type Msg
    = SeedChanged String
    | Next

update : Msg -> Model -> Model
update msg model =
    case msg of
        SeedChanged str ->
            str
                |> String.toInt
                |> Maybe.withDefault 0
        Next ->
            next model

view : Model -> Html Msg
view model =
    div []
        [ input
            [ Attr.type_ "number"
            , Attr.value <| String.fromInt model
            , onInput SeedChanged
            ] []
        , button [ onClick Next ] [ text "next" ]
        ]
```

0以外の整数を入力して"next"ボタンを押すと，押すたびに異なる整数が出力されます．

乱数生成をしている関数は`next : Int -> Int`です．現在の数をseed（乱数の"種"）として取って次の数を返します．
返された数を次の`next`の引数にすることを繰り返すと，2の32乗-1種類の整数をいい感じに一筆書きしてくれます．
（これが論文4ページ目の短いC言語のコードで実現できてしまう，素晴らしい発見です．）

この関数は乱数を出力してくれますが，seedの入力が必要することに気を付けてください．

### 乱数の型

Elmは暗黙に状態を持てないため，ランダムな何かを得る関数はseedも共に返すことになります．

**Elmで自作乱数を利用するためのイメージ**  
```
seed

|  ^ /--> random
|  |/
v  |

next
```

seedは他の`Int`と混ざらないようにカスタム型にし，
seedも合わせて返すことが分かりやすいように`Random`型も定義します．
`Random a`はランダムな`a`を得るための型です．

```elm
type Seed = Seed Int
type alias Rand a = Seed -> ( a, Seed )
```

`Seed Int`というコンストラクタで`Int`を包むことで，`Int`とは異なる型として扱われます．
モジュールを作るときはコンストラクタを公開しなければ，他のモジュールでは分解できない`Seed`型になります．
（このような1要素をラップするだけのコンストラクタは，最適化で除去されるため，パフォーマンスを気にせず気軽に使えるテクニックです．）

一方，ただの関数としても扱いたい`Rand a`はaliasとしています．
`a`は上の[図](#Elmで自作乱数を利用するためのイメージ)のrandomに対応する型です．

これらを利用して，例えば，最大値を指定して整数を取得する関数は以下のように記述できます．

**最大値を指定したランダムな整数**  
```elm
nextIntWithLimit : Int -> Rand Int
nextIntWithLimit excl =
    \(Seed seed) =
        let
            seed_ = next seed
            result = modBy excl seed_
        in
            ( result, Seed seed_ )
```

seedの中身`seed`を取り出して次の`seed_`を求め，剰余算で要求された乱数を求めて，組にして返します．
0が出ないのと，剰余算で僅かに偏りが出ますが，今回はこれでよしとしましょう．

`excl`は"exclusive"（境界を含まない）の短縮形です．
画面解像度の大きく，入力補完もある現代において短縮形は避けるべきと言われますが，
とりさんは長すぎるのも読みにくいと思っているので気分で縮めます．

以上でもう問題はないのですが，よりキレイに関数をまとめるために，2つのユーティリティを追加します．

**Randのユーティリティ**  
```elm
constant : a -> Rand a
constant value =
    \seed -> ( value, seed )

andThen : (a -> Rand b) -> Rand a -> Rand b
andThen f rand =
    \seed ->
        let
            ( a, nextSeed ) =
                rand seed
        in
        f a nextSeed
```

`constant`は見た通り，seedを使わずに定数を返します．
単体で使うことは少ないですが，`List`の再帰関数における`[]`パターンのような立ち位置ですので，とりあえず入れておいてください．

`andThen`は一見分かりにくいですが，`Rand a`(乱数で何かを得る関数)から，`Rand b`(別の何か得る関数)を作るためのものです．これは例を見た方がわかりやすいので，[最大値を指定したランダムな整数](#最大値を指定したランダムな整数)を書き換えます．

**最大値を指定したランダムな整数 andThen**  
```elm
nextInt : Rand Int
nextInt (Seed seed) =
    let
        seed_ = next seed
    in
        ( seed_, Seed seed_ )

nextIntWithLimit : Int -> Rand Int
nextIntWithLimit excl =
    nextInt
        |> andThen (\n ->  modBy excl n |> constant)
```

(0を除く)Int全体から乱数を得る`nextInt`と，それを利用して最大値(境界を含まない)を指定できるようにした`nextIntWithLimit`に分解することができました．

`andThen`の引数は，「乱数で`n`が出たら，剰余を取ったものを必ず返す(constant)`Rand`をつくる」ラムダ式です．
更新した`seed_`が明示的に登場しないので，誤って更新前の`seed`を返してしまうミスが防げます．


また，今回の用途にはややオーバースペックですが，`Rand`を返せるので，`n`の内容で分岐してさらに乱数を引くような使い方もできます．
`andThen`はこのように「乱数を得たらそれを利用して…」という，ある種手続きのような書き味を可能にします．

一度得た乱数で充分，分岐などしないという場合は，`map`も作っておくとよいかもしれません．

```elm
map : (a -> b) -> Rand a -> Rand b
map f =
    andThen (\a -> f a |> constant)
```

:::coffee-break[Randomとモナド]
「[乱数のユーティリティ](#Randのユーティリティ)なんて思いつかない」という人もいるかもしれませんが，頻出のパターンなので実は暗記でいけます．Elmでは主に`andThen`の名前で出現します．（[List.concatMap](https://package.elm-lang.org/packages/elm/core/latest/List#concatMap), [Meybe.andThen](https://package.elm-lang.org/packages/elm/core/latest/Maybe#andThen), [Json.Decode.Decoder.andThen](https://package.elm-lang.org/packages/elm/json/latest/Json-Decode#andThen)など）

型に着目すると，どの関数も`(a -> M b) -> M a -> M b`の共通点がありますね？
この形を作っておくと収まりが良いことが知られています．
Haskellではこの形を関数を持つ`M`を，型クラス`Monad`と名付けています．

`Monad`はこのほかに，Randのユーティリティの`constant : a -> Rand a`にあたる関数も要求する型クラスで，それぞれの関数に，`bind`, `pure`と名前が付いています．
`bind`と`pure`を用意することで，`map : (a -> b) -> Rand a -> Rand b`にあたる関数などが自動で定義されます．
それほど`(a -> M b) -> M a -> M b`の形は便利なので，見つけたら積極的に切り出しておきましょう．

`Monad`は強力ですが，Elmはあえてそこまで抽象化しない，分かりやすさ重視の方針をとっているので，使いこなせなくても大丈夫です．
関数のいい感じの切れ目になるかもしれない，ということだけ覚えておいてください．
:::

### ランダムなIntでシャッフル

並んだカードを一枚ずつ，ランダムなインデックスを選んで山札に加えることを繰り返して，シャッフルされた山札を得ます．

**Listのシャッフル 自前random**  
```elm
shuffle : List a -> Rand (List a)
shuffle list =
    shuffleHelp list []

shuffleHelp : List a -> List a -> Rand (List a)
shuffleHelp rest result =
    case rest of
        [] ->
            constant result
        _ ->
            nextIntWithLimit (List.length rest)
                |> andThen (\idx ->
                    case pick idx rest of
                        Nothing ->  -- never happen
                            \_ -> ( [], Seed 0 )
                        Just ( x, xs ) ->
                            shuffleHelp xs (x :: result)  -- 選んだインデックスの要素をresultに加える
                )

pick : Int -> List a -> Maybe ( a, List a )  -- インデックスが正しいとき Just ( indexの要素, 残りのリスト )
pick idx xs =
    case ( idx, xs ) of
        ( 0, x :: rest ) ->  -- 取り出すindexのとき
            Just ( x, rest )

        ( _, x :: rest ) ->  -- 取り出すindex以外のとき
            pick (idx - 1) rest  -- 先を調べる
                |> Maybe.map (\( y, ys ) -> ( y, x :: ys )) -- この要素は残りリストに

        _ -> -- インデックスが不正
            Nothing
```

:::details[List.foldl版]
```elm
shuffleStep : ( List a, List a ) -> Rand ( List a, List a )
shuffleStep ( rest, result ) =
    case rest of
        [] ->
            constant ( rest, result )
        _ ->
            nextIntWithLimit (List.length rest)
                |> andThen (\idx ->
                    case pick idx rest of
                        Nothing ->  -- never happen
                            \_ -> ( ( [], [] ), Seed 0 )
                        Just ( x, xs ) ->
                            constant ( xs, x :: result )
                )

shuffleFold : List a -> Rand (List a)
shuffleFold list =
    List.foldl
        (\_ rand -> rand |> andThen shuffleStep)
        (constant ( list, [] ))
        list
    |> map Tuple.second
```

`shuffleFold`の最後で，`( result, [] )`から`result`を取り出す`map`が難しいとこですね．
:::

### 山札の補充

では作った関数で山札の補充をしましょう．

`Model`に`seed`を追加し，新品を用意する`freshDeck : List Card`と，`model`にシャッフルして補充する`refill : Model -> Model`を用意します．

```elm
type alias Model =
    { deck : List Card
    , hands : List Card
    , selected : List Bool
    , seed : Seed  -- 乱数の種
    }

initialModel : Model
initialModel =
    { deck = [(Card Heart 1), (Card Heart 2), (Card Heart 3), (Card Heart 4), (Card Heart 5)]
    , hands = [(Card Spade 1), (Card Spade 2), (Card Spade 3), (Card Spade 4), (Card Spade 5)]
    , selected = List.repeat 5 False
    , seed = Seed 42
    }

freshDeck : List Card
freshDeck =
    [ Spade, Heart, Diamond, Club ]
        |> List.concatMap (\suit ->
            List.range 1 13
                |> List.map (\rank -> Card suit rank)
        )

refill : Model -> Model
refill model =
    let
        ( shuffled , nextSeed ) = shuffle freshDeck model.seed
    in
        { model | deck = model.deck ++ shuffled, seed = nextSeed }
```

カードを捨てるときに，足りなかったら補充するようにします．

```elm
update : Msg -> Model -> Model
update msg model =
    case msg of

        ...

        Discard ->
            let
                keeps =
                    zip2 model.hands model.selected
                        |> List.filter (\( _, selected ) -> not selected)
                        |> List.map (\( card, _ ) -> card)
                
                drawNum = 5 - List.length keeps
                
                model_ =  -- 必要なら山札を補充
                    if List.length model.deck < drawNum then
                        refill model
                    else
                        model
                
                newHands =
                    keeps ++ (model_.deck |> List.take drawNum)

                newDeck =
                    model_.deck |> List.drop drawNum
            in
                { model_ | hands = newHands, deck = newDeck, selected = List.repeat 5 False }
```

:::details[山札の補充までの.elm]
```elm
module Main exposing (main)

import Bitwise
import Browser
import Html exposing (..)
import Html.Attributes as Attr
import Html.Events exposing (onCheck, onClick)
import Html.Keyed as Keyed


main =
    Browser.sandbox
        { init = initialModel
        , view = view
        , update = update
        }



-----------
-- MODEL --
-----------

type alias Model =
    { deck : List Card
    , hands : List Card
    , selected : List Bool
    , seed : Seed  -- 乱数の種
    }

type Card = Card Suit Rank

type Suit
    = Spade
    | Heart
    | Diamond
    | Club

suitToString suit =
    case suit of
        Spade -> "♠"
        Heart -> "♥"
        Diamond -> "♦"
        Club -> "♣"

type alias Rank = Int

initialModel : Model
initialModel =
    { deck = [(Card Heart 1), (Card Heart 2), (Card Heart 3), (Card Heart 4), (Card Heart 5)]
    , hands = [(Card Spade 1), (Card Spade 2), (Card Spade 3), (Card Spade 4), (Card Spade 5)]
    , selected = List.repeat 5 False
    , seed = Seed 42
    }

freshDeck : List Card
freshDeck =
    [ Spade, Heart, Diamond, Club ]
        |> List.concatMap (\suit ->
            List.range 1 13
                |> List.map (\rank -> Card suit rank)
        )



------------
-- UPDATE --
------------

type Msg
    = Select Int Bool
    | Discard

update : Msg -> Model -> Model
update msg model =
    case msg of
        Select n value ->
            let
                newSelected = 
                    model.selected
                        |> listUpdateAt n value
            in
                { model | selected = newSelected }

        Discard ->
            let
                drawNum =
                    model.selected
                        |> List.filter identity
                        |> List.length
                
                model_ =
                    if drawNum > List.length model.deck then
                        refill model
                    else
                        model
                
                ( newHands, newDeck ) = draw (zip2 model_.hands model_.selected) model_.deck
            in
                { model_ | deck = newDeck, hands = newHands, selected = List.repeat 5 False }

draw : List ( Card, Bool ) -> List Card -> ( List Card, List Card )
draw hands deck =
    drawHelp hands deck []

drawHelp : List ( Card, Bool ) -> List Card -> List Card -> ( List Card, List Card )
drawHelp hands deck result =
    case hands of
        [] ->  -- 処理すべき残り手札無し
            ( result |> List.reverse, deck )

        ( card, False ) :: rest ->  -- この手札は選択されていない
            drawHelp rest deck (card :: result)

        ( _, True ) :: rest ->  -- この手札は選択されている
            drawHelp rest (List.drop 1 deck) (List.take 1 deck ++ result)

refill : Model -> Model
refill model =
    let
        ( shuffled , nextSeed ) = shuffle freshDeck model.seed
    in
        { model | deck = model.deck ++ shuffled, seed = nextSeed }

listUpdateAt : Int -> a -> List a -> List a
listUpdateAt n value list =
    list
        |> List.indexedMap (\idx a -> if idx == n then value else a)



----------
-- VIEW --
----------

view : Model -> Html Msg
view { hands, selected } =
    let
        cards =
            zip2 hands selected
                |> List.indexedMap cardView
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , button [ onClick Discard ] [ text "すてる" ]
            ]

cardView : Int -> ( Card, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected ) =
    let
        id = suitToClass suit ++ String.fromInt rank

        center =
            [ span [ Attr.class "suit" ]
                [ span [ Attr.class <| suitToClass suit ] [ text <| suitToString suit ]
                ]
            , span [ Attr.class "rank" ] [ text <| String.fromInt rank ]
            ]

        card = 
            ( id
            , label [ Attr.class "card" ]
                [ input
                    [ Attr.type_ "checkbox"
                    , Attr.checked selected
                    , onCheck <| Select n
                    ] []
                , div [ Attr.class "card-center" ] center
                ]
            )
    in
        Keyed.node "div" [ Attr.class "card-slot" ] [ card ]

suitToClass suit =
    case suit of
        Spade -> "spade"
        Heart -> "heart"
        Diamond -> "diamond"
        Club -> "club"



------------
-- RANDOM --
------------

type alias Rand a = Seed -> ( a, Seed )
type Seed = Seed Int

next : Int -> Int
next x =
    let
      y = x |> Bitwise.shiftLeftBy 13 |> Bitwise.xor x
      z = y |> Bitwise.shiftRightBy 17 |> Bitwise.xor y
    in
      z |> Bitwise.shiftLeftBy 5 |> Bitwise.xor z

constant : a -> Rand a
constant value =
    \seed -> ( value, seed )

andThen : (a -> Rand b) -> Rand a -> Rand b
andThen f rand =
    \seed ->
        let
            ( a, nextSeed ) =
                rand seed
        in
        f a nextSeed
 
nextInt : Rand Int
nextInt (Seed seed) =
    let
        seed_ = next seed
    in
        ( seed_, Seed seed_ )

nextIntWithLimit : Int -> Rand Int
nextIntWithLimit excl =
    nextInt
        |> andThen (\n ->  modBy excl n |> constant)

shuffle : List a -> Rand (List a)
shuffle list =
    shuffleHelp list []

shuffleHelp : List a -> List a -> Rand (List a)
shuffleHelp rest result =
    case rest of
        [] ->
            constant result
        _ ->
            nextIntWithLimit (List.length rest)
                |> andThen (\idx ->
                    case pick idx rest of
                        Nothing ->  -- never happen
                            \_ -> ( [], Seed 0 )
                        Just ( x, xs ) ->
                            shuffleHelp xs (x :: result)
                )



-------------
-- UTILITY --
-------------

pick : Int -> List a -> Maybe ( a, List a )
pick idx xs =
    case ( idx, xs ) of
        ( 0, x :: rest ) ->
            Just ( x, rest )

        ( _, x :: rest ) ->
            pick (idx - 1) rest
                |> Maybe.map (\( y, ys ) -> ( y, x :: ys ))

        _ ->
            Nothing

zip2 : List a -> List b -> List ( a, b )
zip2 =
  List.map2 Tuple.pair

zip3 : List a -> List b -> List c -> List ( a, b, c )
zip3 listA listB listC =
    List.map3 (\a b c -> ( a, b, c )) listA listB listC
```
:::

## Rand aについてもう少し考える

前回は`a`型の乱数値を得られる性質を表す型`Rand a`について学びました．
今回はこの型とその信念をもう少し掘り下げましょう．

### nextをそのまま

まずは`Rand a`を使わないとき，前回のXorshift実装`next : Int -> Int`を直接取り扱うことを考えます．
乱数を利用して，A, B, Cの組の型の値を得たいという想定にします．
それぞれの値を得るのに必要な`Int`の数はそれぞれ1, 2, 3としましょう．
64bitの値が欲しいので32bitの乱数2つを並べよう，というような設定です．
（実装がXorshiftだと並べても何の解決にもなりませんが，今回はそこに目をつぶって）

`seed1 : Int`と`Int`からA, B, Cを得るための関数`intToA : Int -> A`, `intToB : Int -> Int -> B`, `intToC : Int -> Int -> Int -> C`が与えられているとすると，以下のようなコードになるでしょう．

**nextをそのまま使った乱数値取得コード**  
```elm
let
    seed2 = next seed1
    a = intToA seed2
    seed3 = next seed2
    seed4 = next seed3
    b = intToB seed3 seed4
    seed5 = next seed4
    seed6 = next seed5
    seed7 = next seed6
    c = intToC seed5 seed6 seed7
in
    ( ( a, b, c ), seed7 )
```

これを毎回書くのは苦ですし，間違いなくseedを取り違えます．

### Rand aを使う

「Seedを与えたら乱数値と次のSeedの組を返す」という部分をまとめた型を作ると，すこしスッキリします．定義は，`type alias Rand a = Seed -> ( a, Seed )`です．

**Randを使った乱数値取得コード**  
```elm
let
    ( a, seed2 ) = nextA seed1
    ( b, seed3 ) = nextB seed2
    ( c, seed4 ) = nextC seed3
in
    ( ( a, b, c ), seed4 )
```

`nextA : Rand A` (`Seed -> ( A, Seed )`)という形に`A`の生成部分をまとめると，
利用側は`Seed`の途中状態を管理しなくて良くなります．

実は上記のコードも`seed1`を引数とすれば`Rand ( A, B, C )`型です．

乱数値を生成する関数を全てこの形にすれば，機械的にseedを受け渡すだけで書くことができます．

**Randの再帰的構造**
```
        ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
        ┃nextABC      a ────────────────────b ────────────────────c ──╂-( a, b, c )→
        ┃   ┏━━━━━━━━┓↑          ┏━━━━━━━━┓↑          ┏━━━━━━━━┓↑  ┃
- seed1 ╂→ ┃nextA   ┃┘        ┌→┃nextB   ┃┘        ┌→┃nextC   ┃┘   ┃
        ┃   ┃        ┃- seed2  ┘  ┃        ┃- seed3  ┘  ┃        ┃────╂- seed4 ──→
        ┃   ┗━━━━━━━━┛            ┗━━━━━━━━┛            ┗━━━━━━━━┛    ┃
        ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

### andThenとconstant

はじめよりは整理されましたが，頑張ってもう一段階まとめましょう．

`Rand`型を作るとき，多くの場合は他の`Rand`型を利用します．

`nextABC : Rand ( A, B, C )`では，`nextA : Rand A`, `nextB : Rand B`, `nextC : Rand C`の間で
`Seed`を受け渡し，得られた`a`, `b`, `c`を組にします．

**Randを使った乱数値取得コード（関数）**  
```elm
nextABC seed1 =
    let
        ( a, seed2 ) = nextA seed1
        ( b, seed3 ) = nextB seed2
        ( c, seed4 ) = nextC seed3
    in
        ( ( a, b, c ), seed4 )
```

受け渡し部分を関数にまとめたものが`andThen`です．
以下のように`Seed`を束縛して次に渡す部分が`andThen`の内部に閉じ込められます．
（とりさんはこれを裏配線と呼んでいます）

**Randを使った乱数値取得コード（関数）**  
```elm
nextABC =
    nextA |> andThen (\a -> 
    nextB |> andThen (\b ->
    nextC |> andThen (\c -> 
        constant ( a, b, c )
    )))
```

constantとandThenの実装が見たくなると思うので再掲します．

**Rand constant, andThen（再掲）**
```elm
constant : a -> Rand a
constant value =
    \seed -> ( value, seed )

andThen : (a -> Rand b) -> Rand a -> Rand b
andThen f rand =
    \seed ->
        let
            ( a, nextSeed ) =
                rand seed
        in
        f a nextSeed
```

`andThen`は`a`と`nextSeed`を束縛して，引数の関数`f`に渡す役割です．

`f`について考えるとき，`nextA |> andThen`のところを例にするとこんがらがるので，短い`nextC |> andThen`を考えます．書き下して変形します．

**andThenの展開**

```elm
nextC |> andThen (\c -> constant ( a, b, c ))
```
↓パイプを計算
```elm
andThen (\c -> constant ( a, b, c )) nextC
```
↓andTnenを展開（aをcに，玉突きでcをc_に改名）
```elm
\seed ->
    let
        ( c, nextSeed ) = nextC seed
    in
        (\c_ -> constant ( a, b, c_ )) c nextSeed
```
↓constantを展開
```elm
\seed ->
    let
        ( c, nextSeed ) = nextC seed
    in
        (\c_ -> (\seed_ -> ( ( a, b, c_ ), seed_ ))) c nextSeed
```
↓ラムダ式に代入
```elm
\seed ->
    let
        ( c, nextSeed ) = nextC seed
    in
        \seed_ -> ( ( a, b, c ), seed_ )) nextSeed
```
↓ラムダ式に代入
```elm
\seed ->
    let
        ( c, nextSeed ) = nextC seed
    in
        ( ( a, b, c ), nextSeed )
```

[元のコード](#Randを使った乱数値取得コード（関数）)のseedの受け渡しとタプルにする部分が`andThen`に委ねられていることが確認できました．

利用側では`andThen`の`f`部分を主に記述することになります．
`f`は「乱数値aが得られたらそれを利用してBの乱数を得る方法(`Rand B`)」です．

連鎖させることで，乱数の結果によって次の乱数の範囲を変えるような複雑な処理が書けます．
逆に乱数を引かないときは`const : a -> Rand a`を使って，型を合せます．

今回の例のように，結果の値で乱数を分岐せず，加工するだけの用途には，
`map : (a -> b) -> Rand a -> Rand b`も用意しておくとより簡潔に書けます．

**Rand mapも定義すると便利**
```elm
map : (a -> b) -> Rand a -> Rand b
map f =
    andThen (\a -> f a |> constant)

map3 : (a -> b -> c -> d) -> Rand a -> Rand b -> Rand c -> Rand d
map3 f x y z =
    x |> andThen (\a ->
    y |> andThen (\b ->
    z |> andThen (\c -> f a b c |> constant)))

nextABC =
    map3 (\a b c -> ( a, b, c ))
    nextA
    nextB
    nextC
```

こちらを使う方が簡潔ですが，純粋関数でフルスペックの乱数を紹介したかったので，`andThen`主体の構成にしました．

:::coffee-break[do記法]

`andThen`は乱数を純粋に扱う上で強力でしたが，
ラムダ式のネストはインデントを無視しないと読み辛い見た目です．

```elm
nextABC =
    nextA |> andThen (\a -> 
    nextB |> andThen (\b ->
    nextC |> andThen (\c -> 
        constant ( a, b, c )
    )))
```

Haskellはこの問題への対処として，do記法を採用しています．

```haskell
nextABC = do
    a <- nextA
    b <- nextB
    c <- nextC
    pure (a, b, c)
```

doはMonadのための糖衣構文で，やっていることは`andThen`と一緒です．

```haskell
do
    x <- mx
    rest
```
↓
```haskell
mx >>= \x -> do
    rest
```

`>>=`は`andThen`に当たる演算子です．

純粋関数型言語であることを維持したまま副作用を扱おうとしてMonadを導入，合成を行うコードの見た目を改善するdo記法を導入，
その結果見た目が手続き型に戻ってきたのは面白いことです．

ちなみにmap版も，より簡潔に

```haskell
nextABC = (,,) <$> nextA <*> nextB <*> nextC
```

と表せます．
:::

## seed設定画面

ポーカーの開発に戻りましょう．

シャッフルはできるようになりましたが，`seed = 42`で固定なため毎回同じ並びになってしまいます．
これを緩和するために，最初にseedを設定する画面を作りましょう．
（TEAには乱数を扱うもう少し便利な機能があるのですが，分かりやすいのでしばらくこのままいきます）

### タイトル画面（仮）を作る

まずは雑にseedの入力欄を作ります．

```elm
view _ =
    div []
        [ h1 [] [ text "ポーカー" ]
        , div []
            [ input [ Attr.type_ "number" ] []
            , button [] [ text "seed決定" ]
            ]
        ]

--view : Model -> Html Msg
--view { hands, selected } =
--    let
--        cards =
--            zip2 hands selected
--                |> List.indexedMap cardView
--    in
--        div []
--            [ div [ Attr.class "card-list" ] cards
--            , button [ onClick Discard ] [ text "すてる" ]
--            ]
```

`Attr.type_ "number"`は数値入力用のインターフェースになります．
（Androidだとソフトキーボードが変わる専用のものになるかも）

見た目が良さそうなら（良いこととする），表示用の値とこれを`titleView`，今までのものを`cardSelectView`と改名し，
`view`で分岐することにします．

```elm
view : Model -> Html Msg
view model =  -- 画面の振り分け
    if model.seed == 0 then  -- seedが0だと現状の乱数は機能しない
        titleView model
    else
        cardSelectView model

titleView _ =
    div []
        [ h1 [] [ text "ポーカー" ]
        , div []
            [ input [ Attr.type_ "number" ] []
            , button [] [ text "seed決定" ]
            ]
        ]

cardSelectView : Model -> Html Msg
cardSelectView { hands, selected } =
    let
        cards =
            zip2 hands selected
                |> List.indexedMap cardView
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , button [ onClick Discard ] [ text "すてる" ]
            ]
```

### inputから数字を取得

inputから数字を取得するには，[XorshiftのElm実装](#XorshiftのElm実装)にあったような，文字列が更新されたときのEventを利用します．

`view`は`input`と`button`にそれぞれ`Msg`（まだ作っていない）を割り当てます．

```elm
...
import Html.Events exposing (onCheck, onClick, onInput)
...

titleView _ =
    div []
        [ h1 [] [ text "ポーカー" ]
        , div []
            [ input [ Attr.type_ "number", onInput UpdateSeed ] []  -- 入力欄
            , button [ onClick SetSeed ] [ text "seed決定" ]  -- 決定ボタン
            ]
        ]
```

`UpdateSeed`と`SetSeed`の`Msg`を追加します．
`onInput : (String -> msg) -> Attribute msg`の`String`のことを忘れずに．

```elm
type Msg
    = UpdateSeed String  -- 入力欄が更新されたとき
    | SetSeed  -- 決定ボタンが押されたとき
    | Select Int Bool
    | Discard
```

それぞれの`Msg`に対する`update`のcaseを追加します．
入力欄の入力中の文字はまだ`Model`に無いですが，`seedString : Stirng`を追加する予定で作ります．

また，山札はseedが決定したときに補充するようにします．

```elm
update : Msg -> Model -> Model
update msg model =
    case msg of
        UpdateSeed str ->  -- 入力欄の更新
            { model | seedString = str }

        SetSeed ->  -- seed決定
            case String.toInt model.seedString of
                Nothing ->  -- 無効な入力
                    model

                Just seed ->  -- 有効な入力
                    let
                        seed_ = Seed seed
                        ( shuffled, nextSeed ) = shuffle freshDeck seed_
                    in
                        { model
                        | deck = shuffled |> List.drop 5
                        , hands = shuffled |> List.take 5
                        , seed = nextSeed
                        }
    ...
```

最後に`Model`に`seedString : Stirng`を追加します．

```elm
type alias Model =
    { deck : List Card
    , hands : List Card
    , selected : List Bool
    , seedString : String  -- seed入力欄の文字列
    , seed : Seed
    }

...

initialModel : Model
initialModel =  -- とりあえず入れておく初期値
    { deck = []
    , hands = []
    , selected = List.repeat 5 False
    , seedString = ""
    , seed = Seed 0
    }
```

:::details[seed設定までの.elm]
```elm
module Main exposing (main)

import Bitwise
import Browser
import Html exposing (..)
import Html.Attributes as Attr
import Html.Events exposing (onCheck, onClick, onInput)
import Html.Keyed as Keyed


main =
    Browser.sandbox
        { init = initialModel
        , view = view
        , update = update
        }



-----------
-- MODEL --
-----------

type alias Model =
    { deck : List Card
    , hands : List Card
    , selected : List Bool
    , seedString : String
    , seed : Seed
    }

type Card = Card Suit Rank

type Suit
    = Spade
    | Heart
    | Diamond
    | Club

suitToString suit =
    case suit of
        Spade -> "♠"
        Heart -> "♥"
        Diamond -> "♦"
        Club -> "♣"

type alias Rank = Int

initialModel : Model
initialModel =
    { deck = []
    , hands = []
    , selected = List.repeat 5 False
    , seedString = ""
    , seed = Seed 0
    }

freshDeck : List Card
freshDeck =
    [ Spade, Heart, Diamond, Club ]
        |> List.concatMap (\suit ->
            List.range 1 13
                |> List.map (\rank -> Card suit rank)
        )



------------
-- UPDATE --
------------

type Msg
    = UpdateSeed String
    | SetSeed
    | Select Int Bool
    | Discard

update : Msg -> Model -> Model
update msg model =
    case msg of
        UpdateSeed str ->
            { model | seedString = str }

        SetSeed ->
            case String.toInt model.seedString of
                Nothing ->
                    model

                Just seed ->
                    let
                        seed_ = Seed seed
                        ( shuffled, nextSeed ) = shuffle freshDeck seed_
                    in
                        { model
                        | deck = shuffled |> List.drop 5
                        , hands = shuffled |> List.take 5
                        , seed = nextSeed
                        }
        Select n value ->
            let
                newSelected = 
                    model.selected
                        |> listUpdateAt n value
            in
                { model | selected = newSelected }

        Discard ->
            let
                drawNum =
                    model.selected
                        |> List.filter identity
                        |> List.length
                
                model_ =
                    if drawNum > List.length model.deck then
                        refill model
                    else
                        model
                
                ( newHands, newDeck ) = draw (zip2 model_.hands model_.selected) model_.deck
            in
                { model_ | deck = newDeck, hands = newHands, selected = List.repeat 5 False }

draw : List ( Card, Bool ) -> List Card -> ( List Card, List Card )
draw hands deck =
    drawHelp hands deck []

drawHelp : List ( Card, Bool ) -> List Card -> List Card -> ( List Card, List Card )
drawHelp hands deck result =
    case hands of
        [] ->  -- 処理すべき残り手札無し
            ( result |> List.reverse, deck )

        ( card, False ) :: rest ->  -- この手札は選択されていない
            drawHelp rest deck (card :: result)

        ( _, True ) :: rest ->  -- この手札は選択されている
            drawHelp rest (List.drop 1 deck) (List.take 1 deck ++ result)

refill : Model -> Model
refill model =
    let
        ( shuffled , nextSeed ) = shuffle freshDeck model.seed
    in
        { model | deck = model.deck ++ shuffled, seed = nextSeed }

listUpdateAt : Int -> a -> List a -> List a
listUpdateAt n value list =
    list
        |> List.indexedMap (\idx a -> if idx == n then value else a)



----------
-- VIEW --
----------

view : Model -> Html Msg
view model =
    if model.seed == Seed 0 then
        titleView model
    else
        cardSelectView model

titleView _ =
    div []
        [ h1 [] [ text "ポーカー" ]
        , div []
            [ input [ Attr.type_ "number", onInput UpdateSeed ] []
            , button [ onClick SetSeed ] [ text "seed決定" ]
            ]
        ]

cardSelectView : Model -> Html Msg
cardSelectView { hands, selected } =
    let
        cards =
            zip2 hands selected
                |> List.indexedMap cardView
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , button [ onClick Discard ] [ text "すてる" ]
            ]

cardView : Int -> ( Card, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected ) =
    let
        id = suitToClass suit ++ String.fromInt rank

        center =
            [ span [ Attr.class "suit" ]
                [ span [ Attr.class <| suitToClass suit ] [ text <| suitToString suit ]
                ]
            , span [ Attr.class "rank" ] [ text <| String.fromInt rank ]
            ]

        card = 
            ( id
            , label [ Attr.class "card" ]
                [ input
                    [ Attr.type_ "checkbox"
                    , Attr.checked selected
                    , onCheck <| Select n
                    ] []
                , div [ Attr.class "card-center" ] center
                ]
            )
    in
        Keyed.node "div" [ Attr.class "card-slot" ] [ card ]

suitToClass suit =
    case suit of
        Spade -> "spade"
        Heart -> "heart"
        Diamond -> "diamond"
        Club -> "club"



------------
-- RANDOM --
------------

type alias Rand a = Seed -> ( a, Seed )
type Seed = Seed Int

next : Int -> Int
next x =
    let
      y = x |> Bitwise.shiftLeftBy 13 |> Bitwise.xor x
      z = y |> Bitwise.shiftRightBy 17 |> Bitwise.xor y
    in
      z |> Bitwise.shiftLeftBy 5 |> Bitwise.xor z

constant : a -> Rand a
constant value =
    \seed -> ( value, seed )

andThen : (a -> Rand b) -> Rand a -> Rand b
andThen f rand =
    \seed ->
        let
            ( a, nextSeed ) =
                rand seed
        in
        f a nextSeed
 
nextInt : Rand Int
nextInt (Seed seed) =
    let
        seed_ = next seed
    in
        ( seed_, Seed seed_ )

nextIntWithLimit : Int -> Rand Int
nextIntWithLimit excl =
    nextInt
        |> andThen (\n ->  modBy excl n |> constant)

shuffle : List a -> Rand (List a)
shuffle list =
    shuffleHelp list []

shuffleHelp : List a -> List a -> Rand (List a)
shuffleHelp rest result =
    case rest of
        [] ->
            constant result
        _ ->
            nextIntWithLimit (List.length rest)
                |> andThen (\idx ->
                    case pick idx rest of
                        Nothing ->  -- never happen
                            \_ -> ( [], Seed 0 )
                        Just ( x, xs ) ->
                            shuffleHelp xs (x :: result)
                )



-------------
-- UTILITY --
-------------

pick : Int -> List a -> Maybe ( a, List a )
pick idx xs =
    case ( idx, xs ) of
        ( 0, x :: rest ) ->
            Just ( x, rest )

        ( _, x :: rest ) ->
            pick (idx - 1) rest
                |> Maybe.map (\( y, ys ) -> ( y, x :: ys ))

        _ ->
            Nothing

zip2 : List a -> List b -> List ( a, b )
zip2 =
  List.map2 Tuple.pair

zip3 : List a -> List b -> List c -> List ( a, b, c )
zip3 listA listB listC =
    List.map3 (\a b c -> ( a, b, c )) listA listB listC
```
:::



## 画面遷移

ランダムにカードを引けるようになったので，次は役の判定機能を追加したいですね．
しかし，そろそろ画面ごとに必要なデータが多くなってきたので，画面遷移を利用した`Model`の整理を行いましょう．

（実際はデータの複雑さはまだまだ許容範囲ですし，必ず画面遷移主導で分離しなくても良いのですが，
見た目に分かりやすい大規模化対策のテクニックとして紹介します）

以下のような画面遷移にするとして話を進めます．

**画面遷移（予定）**
```
タイトル画面

↓seed設定

捨て札選択画面

↓決定 ↑続行

役判定画面
```

タイトル画面は現状seed設定になっている画面，
捨て札選択画面は何回でも引き直しができるようになっている画面，
役判定画面は追加予定の画面です．

### 画面遷移主導のModel設計

以下のように画面遷移の画面ごとに，保持する必要のあるデータをカスタム型で表します．

**画面遷移（SceneとModelの対応）**
```
タイトル画面 TitleScene

↓seed設定

捨て札選択画面 CardSelectScene

↓決定 ↑続行

役判定 ResultScene
```

```elm
type alias Model = Scene

type Scene
    = TitleScene TitleModel
    | CardSelectScene CardSelectModel
    | ResultScene ResultModel

type alias TitleModel =
    { seedString : String
    }

type alias CardSelectModel =
    { deck : List Card
    , hands : List Card
    , selected : List Bool
    , seed : Seed
    }

type alias ResultModel =
    { deck : List Card
    , hands : List Card
    , seed : Seed
    }

...
initialModel : Model
initialModel = TitleScene (TitleModel "42")
```

`Model`はカスタム型`Scene`なので`TitleScene`,`CardSelectScene`,`ResultScene`のいずれかです．
どの`Scene`もレコードを引数に持っています．
今までのレコードの内容が画面ごとに分かれて，直和になっただけです．

例えば，タイトル画面に対応する`TitleScene`は`TitleModel`を伴います．中身は入力中のseed欄の文字列だけです．
描画に必要なデータはこれだけですし，`seed`を設定するのは画面が遷移するときなので`TitleModel`には必要ありません．

使い方は基本的に`case`で分岐するだけなのですが，`view`を見てもらった方が理解が早いでしょう．

### 画面毎のview

`view`はトップレベルで画面ごとに分岐します．前回までの`if`を`case`にします．

```elm
view : Model -> Html Msg
view model =
    -- if model.seed == Seed 0 then
    --     titleView model
    -- else
    --    cardSelectView model
    case model of
        TitleScene titleModel ->
            titleView titleModel

        CardSelectScene cardSelectModel ->
            cardSelectView cardSelectModel

        ResultScene resultModel ->
            resultView resultModel
```

前回までと異なるのはそれぞれの画面の側のview関数で，対応するModelが引数になります．

例えばタイトル画面は，以下のように`TitleModel`を引数に取ります．

```elm
titleView : TitleModel -> Html Msg
titleView { seedString } =
    div []
        [ h1 [] [ text "ポーカー" ]
        , div []
            [ input [ Attr.type_ "number", Attr.value seedString, onInput UpdateSeed ] []
            , button [ onClick SetSeed ] [ text "seed決定" ]
            ]
        ]
```

あまり変化がないので`cardSelectView`は飛ばして`resultView`に行きます．

`resultView`は役を判定して表示する予定ですが，その部分は未実装のハリボテとして次のゲームに進むための`Continue`ボタンをつけます．

```elm
type Msg
    = UpdateSeed String
    | SetSeed
    | Select Int Bool
    | Discard
    | Continue  -- 続行ボタン用

...

resultView : ResultModel -> Html Msg
resultView { hands } =
    let
        cards =
            hands
                |> List.map (\card -> ( card, False ))
                |> List.indexedMap cardView
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , div [] [ text "＜ここに役＞" ]
            , button [ onClick Continue ] [ text "続行" ]
            ]
```

続行ボタン用の`Continue`を`Msg`に追加するのを忘れないように．

### 遷移のupdateを作る

最後は`update`です．

こちらもトップレベルは`Scene`で分岐し，各`*Update`はそれぞれの`*Model`を受け取ります．
異なるのは，返すのが`Model`だということです．

どこにも当てはまらないときに，`Scene`を続けるようにするのがポイントです．
`Scene`に想定外の`Msg`や，逆に抜けがある場合は無反応になります．

```elm
update : Msg -> Model -> Model
update msg model =
    case model of
        TitleScene titleModel -> titleUpdate msg titleModel
        CardSelectScene cardSelectModel -> cardSelectUpdate msg cardSelectModel 
        ResultScene resultModel -> resultUpdate msg resultModel

titleUpdate : Msg -> TitleModel -> Model
titleUpdate msg model =
    case msg of
        UpdateSeed str ->
            TitleScene { model | seedString = str }

        SetSeed ->
            case model.seedString |> String.toInt of
                Nothing ->
                    TitleScene model
                Just n ->
                    let
                        ( shuffled , nextSeed ) = shuffle freshDeck (Seed n)
                    in
                        CardSelectScene
                            { deck = List.drop 5 shuffled
                            , hands = List.take 5 shuffled
                            , selected = List.repeat 5 False
                            , seed = nextSeed
                            }
        _ ->
            TitleScene model

cardSelectUpdate : Msg -> CardSelectModel -> Model
cardSelectUpdate msg model =
    case msg of
        Select n value ->
            let
                newSelected = 
                    model.selected
                        |> listUpdateAt n value
            in
                CardSelectScene { model | selected = newSelected }

        Discard ->
            let
                ( deck, seed ) = refillDeckIfNeed model.deck model.seed
                ( newHands, newDeck ) = draw (zip2 model.hands model.selected) deck
            in
                ResultScene { deck = newDeck, hands = newHands, seed = seed }

        _ ->
            CardSelectScene model

resultUpdate : Msg -> ResultModel -> Model
resultUpdate msg model =
    case msg of
        Continue ->
            let
                ( deck, seed ) = refillDeckIfNeed model.deck model.seed
            in
                CardSelectScene
                    { deck = List.drop 5 deck
                    , hands = List.take 5 deck
                    , selected = List.repeat 5 False
                    , seed = seed
                    }
        _ ->
            ResultScene model

refillDeckIfNeed : List Card -> Seed -> ( List Card, Seed )
refillDeckIfNeed deck seed =
    if List.length deck >= 5 then
        ( deck, seed )
    else
        let
            ( shuffled , nextSeed ) = shuffle freshDeck seed
        in
            ( deck ++ shuffled, nextSeed )
```

今回は`Scene`→`Msg`と2段階で分岐しましたが，このくらいの数なら`( Model, Msg )`の組で分岐しても良いでしょう．

いずれにせよ，愚直でつまらないコードになりますが，読み易いコードとは驚きが少ないものなのです．

:::details[画面遷移までの.elm]
```elm
module Main exposing (main)

import Bitwise
import Browser
import Html exposing (..)
import Html.Attributes as Attr
import Html.Events exposing (onCheck, onClick, onInput)
import Html.Keyed as Keyed


main =
    Browser.sandbox
        { init = initialModel
        , view = view
        , update = update
        }



-----------
-- MODEL --
-----------

type alias Model = Scene

type Scene
    = TitleScene TitleModel
    | CardSelectScene CardSelectModel
    | ResultScene ResultModel

type alias TitleModel =
    { seedString : String
    }

type alias CardSelectModel =
    { deck : List Card
    , hands : List Card
    , selected : List Bool
    , seed : Seed
    }

type alias ResultModel =
    { deck : List Card
    , hands : List Card
    , seed : Seed
    }

type Card = Card Suit Rank

type Suit
    = Spade
    | Heart
    | Diamond
    | Club

suitToString suit =
    case suit of
        Spade -> "♠"
        Heart -> "♥"
        Diamond -> "♦"
        Club -> "♣"

type alias Rank = Int

initialModel : Model
initialModel = TitleScene (TitleModel "42")

freshDeck : List Card
freshDeck =
    [ Spade, Heart, Diamond, Club ]
        |> List.concatMap (\suit ->
            List.range 1 13
                |> List.map (\rank -> Card suit rank)
        )



------------
-- UPDATE --
------------

type Msg
    = UpdateSeed String
    | SetSeed
    | Select Int Bool
    | Discard
    | Continue

update : Msg -> Model -> Model
update msg model =
    case model of
        TitleScene titleModel -> titleUpdate msg titleModel
        CardSelectScene cardSelectModel -> cardSelectUpdate msg cardSelectModel 
        ResultScene resultModel -> resultUpdate msg resultModel

titleUpdate : Msg -> TitleModel -> Model
titleUpdate msg model =
    case msg of
        UpdateSeed str ->
            TitleScene { model | seedString = str }

        SetSeed ->
            case model.seedString |> String.toInt of
                Nothing ->
                    TitleScene model
                Just n ->
                    let
                        ( shuffled , nextSeed ) = shuffle freshDeck (Seed n)
                    in
                        CardSelectScene
                            { deck = List.drop 5 shuffled
                            , hands = List.take 5 shuffled
                            , selected = List.repeat 5 False
                            , seed = nextSeed
                            }
        _ ->
            TitleScene model

cardSelectUpdate : Msg -> CardSelectModel -> Model
cardSelectUpdate msg model =
    case msg of
        Select n value ->
            let
                newSelected = 
                    model.selected
                        |> listUpdateAt n value
            in
                CardSelectScene { model | selected = newSelected }

        Discard ->
            let
                ( deck, seed ) = refillDeckIfNeed model.deck model.seed
                ( newHands, newDeck ) = draw (zip2 model.hands model.selected) deck
            in
                ResultScene { deck = newDeck, hands = newHands, seed = seed }

        _ ->
            CardSelectScene model

resultUpdate : Msg -> ResultModel -> Model
resultUpdate msg model =
    case msg of
        Continue ->
            let
                ( deck, seed ) = refillDeckIfNeed model.deck model.seed
            in
                CardSelectScene
                    { deck = List.drop 5 deck
                    , hands = List.take 5 deck
                    , selected = List.repeat 5 False
                    , seed = seed
                    }
        _ ->
            ResultScene model

refillDeckIfNeed : List Card -> Seed -> ( List Card, Seed )
refillDeckIfNeed deck seed =
    if List.length deck >= 5 then
        ( deck, seed )
    else
        let
            ( shuffled , nextSeed ) = shuffle freshDeck seed
        in
            ( deck ++ shuffled, nextSeed )

draw : List ( Card, Bool ) -> List Card -> ( List Card, List Card )
draw hands deck =
    drawHelp hands deck []

drawHelp : List ( Card, Bool ) -> List Card -> List Card -> ( List Card, List Card )
drawHelp hands deck result =
    case hands of
        [] ->  -- 処理すべき残り手札無し
            ( result |> List.reverse, deck )

        ( card, False ) :: rest ->  -- この手札は選択されていない
            drawHelp rest deck (card :: result)

        ( _, True ) :: rest ->  -- この手札は選択されている
            drawHelp rest (List.drop 1 deck) (List.take 1 deck ++ result)

listUpdateAt : Int -> a -> List a -> List a
listUpdateAt n value list =
    list
        |> List.indexedMap (\idx a -> if idx == n then value else a)



----------
-- VIEW --
----------

view : Model -> Html Msg
view model =
    case model of
        TitleScene titleModel ->
            titleView titleModel

        CardSelectScene cardSelectModel ->
            cardSelectView cardSelectModel

        ResultScene resultModel ->
            resultView resultModel

titleView : TitleModel -> Html Msg
titleView { seedString } =
    div []
        [ h1 [] [ text "ポーカー" ]
        , div []
            [ input [ Attr.type_ "number", Attr.value seedString, onInput UpdateSeed ] []
            , button [ onClick SetSeed ] [ text "seed決定" ]
            ]
        ]

cardSelectView : CardSelectModel -> Html Msg
cardSelectView { hands, selected } =
    let
        cards =
            zip2 hands selected
                |> List.indexedMap cardView
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , button [ onClick Discard ] [ text "すてる" ]
            ]

cardView : Int -> ( Card, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected ) =
    let
        id = suitToClass suit ++ String.fromInt rank

        center =
            [ span [ Attr.class "suit" ]
                [ span [ Attr.class <| suitToClass suit ] [ text <| suitToString suit ]
                ]
            , span [ Attr.class "rank" ] [ text <| String.fromInt rank ]
            ]

        card = 
            ( id
            , label [ Attr.class "card" ]
                [ input
                    [ Attr.type_ "checkbox"
                    , Attr.checked selected
                    , onCheck <| Select n
                    ] []
                , div [ Attr.class "card-center" ] center
                ]
            )
    in
        Keyed.node "div" [ Attr.class "card-slot" ] [ card ]

suitToClass suit =
    case suit of
        Spade -> "spade"
        Heart -> "heart"
        Diamond -> "diamond"
        Club -> "club"

resultView : ResultModel -> Html Msg
resultView { hands } =
    let
        cards =
            hands
                |> List.map (\card -> ( card, False ))
                |> List.indexedMap cardView
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , div [] [ text "＜ここに役＞" ]
            , button [ onClick Continue ] [ text "続行" ]
            ]



------------
-- RANDOM --
------------

type alias Rand a = Seed -> ( a, Seed )
type Seed = Seed Int

next : Int -> Int
next x =
    let
      y = x |> Bitwise.shiftLeftBy 13 |> Bitwise.xor x
      z = y |> Bitwise.shiftRightBy 17 |> Bitwise.xor y
    in
      z |> Bitwise.shiftLeftBy 5 |> Bitwise.xor z

constant : a -> Rand a
constant value =
    \seed -> ( value, seed )

andThen : (a -> Rand b) -> Rand a -> Rand b
andThen f rand =
    \seed ->
        let
            ( a, nextSeed ) =
                rand seed
        in
        f a nextSeed
 
nextInt : Rand Int
nextInt (Seed seed) =
    let
        seed_ = next seed
    in
        ( seed_, Seed seed_ )

nextIntWithLimit : Int -> Rand Int
nextIntWithLimit excl =
    nextInt
        |> andThen (\n ->  modBy excl n |> constant)

shuffle : List a -> Rand (List a)
shuffle list =
    shuffleHelp list []

shuffleHelp : List a -> List a -> Rand (List a)
shuffleHelp rest result =
    case rest of
        [] ->
            constant result
        _ ->
            nextIntWithLimit (List.length rest)
                |> andThen (\idx ->
                    case pick idx rest of
                        Nothing ->  -- never happen
                            \_ -> ( [], Seed 0 )
                        Just ( x, xs ) ->
                            shuffleHelp xs (x :: result)
                )



-------------
-- UTILITY --
-------------

pick : Int -> List a -> Maybe ( a, List a )
pick idx xs =
    case ( idx, xs ) of
        ( 0, x :: rest ) ->
            Just ( x, rest )

        ( _, x :: rest ) ->
            pick (idx - 1) rest
                |> Maybe.map (\( y, ys ) -> ( y, x :: ys ))

        _ ->
            Nothing

zip2 : List a -> List b -> List ( a, b )
zip2 =
  List.map2 Tuple.pair

zip3 : List a -> List b -> List c -> List ( a, b, c )
zip3 listA listB listC =
    List.map3 (\a b c -> ( a, b, c )) listA listB listC
```
:::


## 役の判定

`resultView`に表示する役を判定します．
独立性の高い箇所なので，みんなで手分けしてやりましょう．

役は以下のものを想定します．

**役の一覧**
```elm
type PorkerHand
    = RoyalFlush  -- A,K,Q,J,10でかつ全てのスートが一致
    | StraightFlush  -- 全てのカードのランクが連続かつスートが一致
    | FourOfAKind  -- 同じランクのカードが4枚
    | FullHouse  -- 同じランクがカードが3枚かつ残り2枚のランクが一致
    | Flush  -- 全てのカードのスートが一致
    | Straight  -- 全てのカードのランクが連続
    | ThreeOfAKind  -- 同じランクのカードが3枚
    | TwoPair  -- 同じランクのカードが2枚ずつ2組
    | JacksOrBetter  -- 同じランクのカードが2枚 ただしJ,Q,K,A
```

役の判定関数は`checkPorkerHand : List Card -> Maybe PorkerHand`とし，
内部で複数の補助関数，`check＜役の名前＞ : List Card -> Maybe PorkerHand`を利用して役を上から判定します．

```elm
checkPorkerHand : List Card -> Maybe PorkerHand
checkPorkerHand hands =
    checkRoyalFlush hands
        |> orElse (checkStraightFlush hands)
        |> orElse (checkFourOfAKind hands)
        ...
        |> orElse (checkJacksOrBetter hands)

orElse : Maybe a -> Maybe a -> Maybe a
orElse maybe1 maybe2 =
    case maybe2 of
        Just _ -> maybe2
        Nothing -> maybe1
```

役の判定ができたら，`resultView`の`＜ここに役＞`の部分に文字列を入れます．

```elm
resultView : ResultModel -> Html Msg
resultView { hands } =
    let
        cards =
            hands
                |> List.map (\card -> ( card, False ))
                |> List.indexedMap cardView

        handName =
            hands
                |> checkPorkerHand
                |> Maybe.map porkerHandToString
                |> Maybe.withDefault "役なし"
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , div [] [ text handName ]
            , button [ onClick Continue ] [ text "続行" ]
            ]

porkerHandToString : PorkerHand -> String
porkerHandToString porkerHand =
    case porkerHand of
        RoyalFlush -> "👑🌈🎆ロイヤルフラッシュ🎆🌈👑"
        StraightFlush -> "🌟⚡ストレートフラッシュ⚡🌟"
        FourOfAKind -> "💥💥フォーカード💥💥"
        FullHouse -> "🏠🎊フルハウス🎊🏠"
        Flush -> "✨🌊フラッシュ🌊✨"
        Straight -> "🎢🔥ストレート🔥🎢"
        ThreeOfAKind -> "🎯🎯スリーカード🎯🎯"
        TwoPair -> "✌️ツーペア✌️"
        JacksOrBetter -> "🅹ワンペア🅹"
```

これで役が表示されるはずです．あとはみなさんで手分けして役を実装しましょう．

動作確認は`titleUpdate`の`SetSeed`（捨て札選択画面への遷移）のときに手札を仕込むと良いでしょう．

:::spoiler[全てが一致系の役]
手札は必ず5枚あるので，一枚目が何か確認して残りが一致することを確認します．
:::

:::spoiler[ペアの判定]
rankで[ソート](https://package.elm-lang.org/packages/elm/core/latest/List#sortBy)するとペアは隣り合います．
:::



## フレームワークで乱数を扱う

今までは手製の[Xorshift](#XorshiftのElm実装)を使っていましたが，TEAには乱数を扱える機構があります．
[Model-View-Update](#Model-View-Update)で触れた，[`Browser.element`](https://package.elm-lang.org/packages/elm/browser/latest/Browser#element)以降で扱うことができます．

### Browser.element

`Browser.element`は基本的に`Browser.sandbox`の上位互換なので，まずは動作が変わらないように書き換えてみましょう．主要な関数を互換な形に書き換えながら，追加機能の箇所を解説します．

`Browser.sandbox`と`Browser.element`の型を並べます．

```elm
sandbox :
    { init : model
    , view : model -> Html msg
    , update : msg -> model -> model
    }
    -> Program () model msg

element :
    { init : flags -> ( model, Cmd msg )
    , view : model -> Html msg
    , update : msg -> model -> ( model, Cmd msg )
    , subscriptions : model -> Sub msg
    }
    -> Program flags model msg
```

`view`は変更なし，`init`と`update`の型が変わり，`subscriptions`という新要素が追加されました．

**init**
```elm
init : () -> ( Model, Cmd Msg )
init _ = ( initialModel, Cmd.none )
```

今までは`initialModel : Model`という定数を渡していましたが，`element`では引数を1つ取る関数を渡します．この引数（`flags`）はアプリ起動時にJavaScript側から値を与えるためのものです．

今回は特に使わないので`()`型として，引数も`_`で無視します．
`()`は何にも使えない特殊な型です．副作用のある言語には，返り値が無いときにこの型を指定するものもあります．

`Model`と`Cmd Msg`の組を返すようになっていますが，`Cmd`の役割は`update`で説明します．


今までの`update`関数を`updateOld`に改名し，新しい`update`を以下のように定義します．

**update**
```elm
update : Msg -> Model -> ( Model, Cmd Msg )
update msg model = ( updateOld msg model, Cmd.none )
```

`Cmd`はcommandの略で，フレームワークに何かをしてもらうための指示を表す型です．例えばHTTPでデータを取得してきてもらうとか，乱数を生成してもらうとかです．

`update`は今までは「このメッセージを受け取ったらModelをこうしてくれ」という動作を指定しましたが，今度は「Modelをこうしてくれ，ついでにこれをやってくれ」と指定します．

`init`も同様に，アプリの起動時にやってほしいことを指定できます．

今回は特に何もしてもらうことがないので，[`Cmd.none : Cmd msg`](https://package.elm-lang.org/packages/elm/core/latest/Platform-Cmd#none)を返しています．
複数の指示を出したいときには[`Cmd.batch : List (Cmd msg) -> Cmd msg`](https://package.elm-lang.org/packages/elm/core/latest/Platform-Cmd#batch)でまとめて1つのCmdにします．

**subscriptions**
```elm
subscriptions : Model -> Sub Msg
subscriptions model = Sub.none
```

`Sub`はsubscriptionの略で，外部のイベントの購読を表す型です．
例えば「1秒ごとに現在時刻を教えてくれ」といったものです．

`Cmd`はあるときにやってほしいことを指定するのに対し，`Sub`は今後受け取りたいイベントを指定します．
`subscriptions`は`Model`を引数にとるので，画面によって購読するイベントを変えることもできます．

今回は特に購読したいイベントがないので，`Cmd.none`に相当する[`Sub.none`](https://package.elm-lang.org/packages/elm/core/latest/Platform-Sub#none)を返します．
こちらにも[`Sub.batch`](https://package.elm-lang.org/packages/elm/core/latest/Platform-Sub#batch)があります．

以上の関数を用意したので，`main`を書き換えます．

**main**
```elm
main : Program () Model Msg
main =
    Browser.element
        { init = init
        , view = view
        , update = update
        , subscriptions = subscriptions
        }
```

COMPILEを押して，今までと同じように遊べることを確認しましょう．（わざわざ書き換えたのに何も変わらなかったら成功です）

### Cmd, SubとMsg

フレームワークに指示を出せるようになりましたが，その結果をどうやって受け取れば良いでしょうか．

`Cmd Msg`，`Sub Msg`と書いたときに，どこかで見たような感じがしませんか？ `Html Msg`です．
いずれも`Msg`という型引数を伴います．

例えば1秒ごとに時刻を取得するSubを作る関数に，[`Time.every`](https://package.elm-lang.org/packages/elm/time/latest/Time#every)があります．

```elm
every : Float -> (Posix -> msg) -> Sub msg
```

第1引数はミリ秒で，例えば1000を指定します．`Posix`は`Time`モジュールの時刻を表す型です．

```elm
type Msg = Tick Time.Posix
subscriptions : Model -> Sub Msg
subscriptions model = Time.every 1000 Tick
```

第2引数の`Tick : Time.Posix -> Msg`で，得られた時刻をメッセージにする方法を指定しています．
[チェックボックス](#メッセージの作成)で利用した`onCheck`も，`Bool -> msg`という関数を引数に取っていましたね．

`Cmd`も同じように，結果をメッセージにして`update`に渡してもらうことができます．
外部から値を得られるようになっても，その値を引数にとる純粋な関数を書く，という我々のやることは変わりません．
（ちなみに`Time.every`を試したい人は`elm/time`を追加して`import Time`してください．今回は使いません）

### Random.Generator

さて，いよいよ乱数を扱いましょう．

Ellieで左の段ボール箱のアイコンから`elm/random`パッケージをinstallし，
コードに`import Random`も追加して置いてください．

まずは[Randomモジュール](https://package.elm-lang.org/packages/elm/random/latest/Random)のドキュメントを眺めてみてください．

- `Random.Seed`
- `Random.Generator a`
- `Random.constant : a -> Generator a`
- `Random.andThen : (a -> Generator b) -> Generator a -> Generator b`
- `Random.map : (a -> b) -> Generator a -> Generator b`

なんと見覚えのある関数でしょう．
Elmの`Random.Generator a`は今まで我々が使っていた`Rand a`と実質同じものです．

`Random.Generator`の中身は公開されていないので，`Rand`のように直接関数として適用することはできませんが，その代わりの関数があります．

```elm
Random.step : Random.Generator a -> Random.Seed -> ( a, Random.Seed )
```

この型の`Random.Generator a`を`Rand a`に置き換えてみると，今までの乱数の利用の仕方と同じなのが分かるでしょう．

`Random`には整数の範囲を指定する[`int : Int -> Int -> Generator Int`](https://package.elm-lang.org/packages/elm/random/latest/Random#int)もあります．こちらは指定した上下限をどちらも含むので，今までの`nextIntWithLimit excl`に相当するのは`Random.int 0 (excl - 1)`です．

というわけで，シャッフルのコードを`Random`モジュールを使ったものに書き換えます．

**Listのシャッフル Random.Generator**
```elm
shuffle : List a -> Random.Generator (List a)
shuffle list =
    shuffleHelp list []

shuffleHelp : List a -> List a -> Random.Generator (List a)
shuffleHelp rest result =
    case rest of
        [] ->
            Random.constant result
        _ ->
            Random.int 0 (List.length rest - 1)
                |> Random.andThen (\idx ->
                    case pick idx rest of
                        Nothing ->  -- never happen
                            Random.constant []
                        Just ( x, xs ) ->
                            shuffleHelp xs (x :: result)
                )
```

型と関数名を取り換えただけで，シャッフルのロジックにはほとんど手を加えていません．
散々苦労した`andThen`を使ったコードがそのまま使えましたね．

:::note[自分でseedを管理するなら]
`Random.initialSeed : Int -> Random.Seed`と先ほどの`Random.step`を利用すれば，今まで通り自分でseedを管理することもできます．この場合は`Browser.sandbox`のままで使えます．
同じseedで同じ乱数列を得たい場合などには便利ですが，今回はseedの管理もフレームワークに任せます．
:::

### Random.generate

乱数をフレームワークで生成してもらうには，[`Random.generate`](https://package.elm-lang.org/packages/elm/random/latest/Random#generate)を利用します．

```elm
generate : (a -> msg) -> Random.Generator a -> Cmd msg
```

`Random.Generator a`と，得られた`a`からメッセージを作る関数を渡すと，`Cmd msg`が得られます．

例えばシャッフル済みの山札を得たいのであれば，`Msg`の選択肢に`GotDeck (List Card)`を追加して，

```elm
Random.generate GotDeck (shuffle freshDeck)
```

という`Cmd Msg`を作れば良いわけです．
この式は山札をシャッフルしているのではなく，「山札をシャッフルして`GotDeck`というメッセージで結果を返してほしい」という指示を作っているだけです．

**乱数をフレームワークに任せるイメージ**
```
  Elmのコード             フレームワーク

  update
    |
    +-- Cmd Msg --------->  Generatorにseedを渡す
                                  |
                            次のseedを保持
                                  |
  update <-- Msg ---------- GotDeck shuffled
```

以前の実装で`update`の中でやっていたseedの受け渡しは，フレームワーク（正確にはRandomのフレームワークとの連携部分）がやってくれます．
初期seedも用意してくれるので，もうseedを`Model`で保持する必要も，ユーザーに入力してもらう必要もありません．

一つ気を付けるのは，乱数を要求したときの`update`と，結果を受け取るときの`update`は別の呼出しになることです．結果が返ってくるまでの`Model`も考える必要があります．

### ポーカーアプリに組み込む

実際にポーカーアプリを改造していきましょう．先ほどの`GotDeck`は説明用で，実際にはもう少し楽をして，山札でなくシャッフル結果を反映した`Model`を返してもらうことにします．

まず`Model`からseed関連のものを取り除きます．タイトル画面は「はじめる」ボタンだけにするので，`TitleModel`も不要になりました．

```elm
type alias Model = Scene

type Scene
    = TitleScene
    | WaitingScene Scene
    | CardSelectScene CardSelectModel
    | ResultScene ResultModel

type alias CardSelectModel =
    { deck : List Card
    , hands : List Card
    , selected : List Bool
    }

type alias ResultModel =
    { deck : List Card
    , hands : List Card
    }

initialModel : Model
initialModel = TitleScene
```

`WaitingScene`はフレームワークから乱数生成の結果が返ってくるのを待つ状態です．待っている間にもう一度ボタンを押して乱数を要求できてしまうとややこしいので，`Scene`を分けました．

待っている間にも今までの画面を表示できるように，引数に現在の`Scene`を持たせています．（わざわざ付けたカードめくりアニメーションのために，カードの要素を一旦消さないようにするのです）

`Msg`もseed関連のものを除き，代わりにゲーム開始の`Start`と，乱数生成の結果を反映する`GotModel`を追加します．

```elm
type Msg
    = Start
    | Select Int Bool
    | Discard
    | Continue
    | GotModel Model
```

タイトル画面で`Start`を受け取ったときにやりたいことは，山札をシャッフルして，手札を5枚配って，捨て札選択画面に遷移することです．
まずはシャッフル後の山札から捨て札選択画面の`Model`を作る部分を関数にしましょう．

```elm
deal : List Card -> Model
deal deck =
    CardSelectScene
        { deck = List.drop 5 deck
        , hands = List.take 5 deck
        , selected = List.repeat 5 False
        }
```

さて，ここで`Rand`を作ったときに定義した`map`を思い出してください．`Random.map`を利用すれば，ランダムな山札を得る方法から，ランダムな`Model`を得る方法を作れます．

```elm
shuffle freshDeck |> Random.map deal
```

これで`Random.Generator Model`が得られました．
`Random.generate`に渡して，`GotModel`で受け取るようにします．この処理は他の画面でも利用するので関数にしておきます．

```elm
requestModel : Model -> Random.Generator Model -> ( Model, Cmd Msg )
requestModel model generator =
    ( WaitingScene model, Random.generate GotModel generator )
```

これでタイトル画面の`update`がスッキリ書けます．

```elm
titleUpdate : Msg -> ( Model, Cmd Msg )
titleUpdate msg =
    case msg of
        Start ->
            shuffle freshDeck
                |> Random.map deal
                |> requestModel TitleScene

        _ ->
            ( TitleScene, Cmd.none )
```

`titleUpdate`に渡す`TitleModel`はもう無いので，引数は`Msg`だけです．

### 山札の補充もGeneratorにする

残り2画面も`Cmd`を返すようにするのですが，その前に山札の補充をどうするか考えます．

`refillDeckIfNeed`は，山札の残りが少なくなったときだけ新たなシャッフルを必要とする関数でした．
今までは`Seed`を受け取って山札と次の`Seed`の組を返していましたが，これも`Random.Generator`で表せます．

```elm
refillDeckIfNeed : List Card -> Random.Generator (List Card)
refillDeckIfNeed deck =
    if List.length deck >= 5 then
        Random.constant deck
    else
        shuffle freshDeck
            |> Random.map (\shuffled -> deck ++ shuffled)
```

こうすれば補充が必要かどうかを利用側では気にしなくてよいですね．
`Random.constant`は乱数を使わないので，山札が十分残っていればseedも進みません．

捨て札選択画面では，補充後の山札からカードを引いて役判定画面に遷移します．タイトル画面と同じように`Random.map`して`requestModel`に渡します．

```elm
cardSelectUpdate : Msg -> CardSelectModel -> ( Model, Cmd Msg )
cardSelectUpdate msg model =
    case msg of
        Select n value ->
            let
                newSelected =
                    model.selected
                        |> listUpdateAt n value
            in
                ( CardSelectScene { model | selected = newSelected }, Cmd.none )

        Discard ->
            refillDeckIfNeed model.deck
                |> Random.map (\deck ->
                    let
                        ( newHands, newDeck ) = draw (zip2 model.hands model.selected) deck
                    in
                        ResultScene { deck = newDeck, hands = newHands }
                )
                |> requestModel (CardSelectScene model)

        _ ->
            ( CardSelectScene model, Cmd.none )
```

役判定画面から次のゲームに進む場合には，先ほど作った`deal`も利用できます．

```elm
resultUpdate : Msg -> ResultModel -> ( Model, Cmd Msg )
resultUpdate msg model =
    case msg of
        Continue ->
            refillDeckIfNeed model.deck
                |> Random.map deal
                |> requestModel (ResultScene model)

        _ ->
            ( ResultScene model, Cmd.none )
```

どちらも乱数が不要な場合にも`Cmd`で結果を受け取るようにしました．補充するかどうかで`update`の処理を分けなくて済むのがメリットです．

最後にトップレベルの`update`を書き換えます．先ほど改名した`updateOld`は不要になります．

```elm
update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case model of
        TitleScene -> titleUpdate msg
        CardSelectScene cardSelectModel -> cardSelectUpdate msg cardSelectModel
        ResultScene resultModel -> resultUpdate msg resultModel
        WaitingScene _ ->
            case msg of
                GotModel newModel -> ( newModel, Cmd.none )
                _ -> ( model, Cmd.none )
```

`WaitingScene`で`GotModel`を受け取ったら，その`Model`に遷移するだけです．タイトル画面からでも役判定画面からでも同じです．待っている間の他のメッセージは無視します．

### viewを直す

`Model`を変更したので，`view`と`titleView`も書き換えます．`WaitingScene`では，待つ前の画面を表示します．

```elm
view : Model -> Html Msg
view model =
    case model of
        TitleScene ->
            titleView

        WaitingScene previous ->
            view previous

        CardSelectScene cardSelectModel ->
            cardSelectView cardSelectModel

        ResultScene resultModel ->
            resultView resultModel

titleView : Html Msg
titleView =
    div []
        [ h1 [] [ text "ポーカー" ]
        , button [ onClick Start ] [ text "はじめる" ]
        ]
```

`WaitingScene`では再帰的に`view`を呼び出して，待つ前と同じHtmlを作っています．見た目は同じでも，`update`は`WaitingScene`の分岐を通るので，新たな乱数の要求はしません．

`cardSelectView`と`resultView`はseedに依存していなかったのでそのままで良いです．
後は自作乱数の`Seed`，`Rand`，`next`，`nextInt`，`nextIntWithLimit`，`constant`，`andThen`（他にも作った人は`map`など）と，`import Bitwise`を取り除きましょう．

COMPILEして，seedを設定せずに遊べること，何度も「続行」して山札が補充されても遊び続けられることを確認したら完成です！

### おわりに

いかがでしたか？純粋関数でアプリをつくるイメージがついたでしょうか？

Html MsgでHTMLを作るときも，Random.Generator aで乱数を作るときも，Cmd Msgでフレームワークに指示するときも，Elmのコード上では何か動作をするわけではなく，動作をすることを表す値を作っているだけでしたね．
それらの値を利用して実際にアプリを動かすのがフレームワークの役割です．

プログラムを書くとは，コマンド列を並べる事のみを指すのでなく，
最初にREPLでやったような純粋な関数定義をならべることでも実現できる，と実感できたなら幸いです．

:::details[みんなで書いたやつ.elm]

役の判定は不完全ですが，せっかくなのでみんなで埋めたものを最後に載せておきます．

```elm
module Main exposing (main)

import Browser
import Html exposing (..)
import Html.Attributes as Attr
import Html.Events exposing (onCheck, onClick)
import Html.Keyed as Keyed
import Random
import Set


main : Program () Model Msg
main =
    Browser.element
        { init = init
        , view = view
        , update = update
        , subscriptions = subscriptions
        }

init : () -> ( Model, Cmd Msg )
init _ = ( initialModel, Cmd.none )

subscriptions : Model -> Sub Msg
subscriptions model = Sub.none


-----------
-- MODEL --
-----------

type alias Model = Scene

type Scene
    = TitleScene
    | WaitingScene Scene
    | CardSelectScene CardSelectModel
    | ResultScene ResultModel

type alias CardSelectModel =
    { deck : List Card
    , hands : List Card
    , selected : List Bool
    }

type alias ResultModel =
    { deck : List Card
    , hands : List Card
    }

type Card = Card Suit Rank

type Suit
    = Spade
    | Heart
    | Diamond
    | Club

suitToString suit =
    case suit of
        Spade -> "♠"
        Heart -> "♥"
        Diamond -> "♦"
        Club -> "♣"

type alias Rank = Int

initialModel : Model
initialModel = TitleScene

freshDeck : List Card
freshDeck =
    [ Spade, Heart, Diamond, Club ]
        |> List.concatMap (\suit ->
            List.range 1 13
                |> List.map (\rank -> Card suit rank)
        )


------------
-- UPDATE --
------------

type Msg
    = Start
    | Select Int Bool
    | Discard
    | Continue
    | GotModel Model

update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case model of
        TitleScene -> titleUpdate msg
        CardSelectScene cardSelectModel -> cardSelectUpdate msg cardSelectModel
        ResultScene resultModel -> resultUpdate msg resultModel
        WaitingScene _ ->
            case msg of
                GotModel newModel -> ( newModel, Cmd.none )
                _ -> ( model, Cmd.none )

titleUpdate : Msg -> ( Model, Cmd Msg )
titleUpdate msg =
    case msg of
        Start ->
            shuffle freshDeck
                |> Random.map deal
                |> requestModel TitleScene

        _ ->
            ( TitleScene, Cmd.none )

cardSelectUpdate : Msg -> CardSelectModel -> ( Model, Cmd Msg )
cardSelectUpdate msg model =
    case msg of
        Select n value ->
            let
                newSelected =
                    model.selected
                        |> listUpdateAt n value
            in
                ( CardSelectScene { model | selected = newSelected }, Cmd.none )

        Discard ->
            refillDeckIfNeed model.deck
                |> Random.map (\deck ->
                    let
                        ( newHands, newDeck ) = draw (zip2 model.hands model.selected) deck
                    in
                        ResultScene { deck = newDeck, hands = newHands }
                )
                |> requestModel (CardSelectScene model)

        _ ->
            ( CardSelectScene model, Cmd.none )

resultUpdate : Msg -> ResultModel -> ( Model, Cmd Msg )
resultUpdate msg model =
    case msg of
        Continue ->
            refillDeckIfNeed model.deck
                |> Random.map deal
                |> requestModel (ResultScene model)

        _ ->
            ( ResultScene model, Cmd.none )

deal : List Card -> Model
deal deck =
    CardSelectScene
        { deck = List.drop 5 deck
        , hands = List.take 5 deck
        , selected = List.repeat 5 False
        }

requestModel : Model -> Random.Generator Model -> ( Model, Cmd Msg )
requestModel model generator =
    ( WaitingScene model, Random.generate GotModel generator )

refillDeckIfNeed : List Card -> Random.Generator (List Card)
refillDeckIfNeed deck =
    if List.length deck >= 5 then
        Random.constant deck
    else
        shuffle freshDeck
            |> Random.map (\shuffled -> deck ++ shuffled)

draw : List ( Card, Bool ) -> List Card -> ( List Card, List Card )
draw hands deck =
    drawHelp hands deck []

drawHelp : List ( Card, Bool ) -> List Card -> List Card -> ( List Card, List Card )
drawHelp hands deck result =
    case hands of
        [] ->  -- 処理すべき残り手札無し
            ( result |> List.reverse, deck )

        ( card, False ) :: rest ->  -- この手札は選択されていない
            drawHelp rest deck (card :: result)

        ( _, True ) :: rest ->  -- この手札は選択されている
            drawHelp rest (List.drop 1 deck) (List.take 1 deck ++ result)

listUpdateAt : Int -> a -> List a -> List a
listUpdateAt n value list =
    list
        |> List.indexedMap (\idx a -> if idx == n then value else a)


----------
-- VIEW --
----------

view : Model -> Html Msg
view model =
    case model of
        TitleScene ->
            titleView

        WaitingScene previous ->
            view previous

        CardSelectScene cardSelectModel ->
            cardSelectView cardSelectModel

        ResultScene resultModel ->
            resultView resultModel

titleView : Html Msg
titleView =
    div []
        [ h1 [] [ text "ポーカー" ]
        , button [ onClick Start ] [ text "はじめる" ]
        ]

cardSelectView : CardSelectModel -> Html Msg
cardSelectView { hands, selected } =
    let
        cards =
            zip2 hands selected
                |> List.indexedMap cardView
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , button [ onClick Discard ] [ text "すてる" ]
            ]

cardView : Int -> ( Card, Bool ) -> Html Msg
cardView n ( (Card suit rank), selected ) =
    let
        id = suitToClass suit ++ String.fromInt rank

        center =
            [ span [ Attr.class "suit" ]
                [ span [ Attr.class <| suitToClass suit ] [ text <| suitToString suit ]
                ]
            , span [ Attr.class "rank" ] [ text <| String.fromInt rank ]
            ]

        card =
            ( id
            , label [ Attr.class "card" ]
                [ input
                    [ Attr.type_ "checkbox"
                    , Attr.checked selected
                    , onCheck <| Select n
                    ] []
                , div [ Attr.class "card-center" ] center
                ]
            )
    in
        Keyed.node "div" [ Attr.class "card-slot" ] [ card ]

suitToClass suit =
    case suit of
        Spade -> "spade"
        Heart -> "heart"
        Diamond -> "diamond"
        Club -> "club"

resultView : ResultModel -> Html Msg
resultView { hands } =
    let
        cards =
            hands
                |> List.map (\card -> ( card, False ))
                |> List.indexedMap cardView

        handName =
            hands
                |> detectPorkerHand
                |> Maybe.map porkerHandToString
                |> Maybe.withDefault "役なし"
    in
        div []
            [ div [ Attr.class "card-list" ] cards
            , div [] [ text handName ]
            , button [ onClick Continue ] [ text "続行" ]
            ]



-----------------
-- PORKER HAND --
-----------------

type PorkerHand
    = RoyalFlush  -- A,K,Q,J,10でかつ全てのスートが一致
    | StraightFlush  -- 全てのカードのランクが連続かつスートが一致
    | FourOfAKind  -- 同じランクのカードが4枚
    | FullHouse  -- 同じランクがカードが3枚かつ残り2枚のランクが一致
    | Flush  -- 全てのカードのスートが一致
    | Straight  -- 全てのカードのランクが連続
    | ThreeOfAKind  -- 同じランクのカードが3枚
    | TwoPair  -- 同じランクのカードが2枚ずつ2組
    | JacksOrBetter  -- 同じランクのカードが2枚 ただしJ,Q,K,A

porkerHandToString : PorkerHand -> String
porkerHandToString porkerHand =
    case porkerHand of
        RoyalFlush -> "👑🌈🎆ロイヤルフラッシュ🎆🌈👑"
        StraightFlush -> "🌟⚡ストレートフラッシュ⚡🌟"
        FourOfAKind -> "💥💥フォーカード💥💥"
        FullHouse -> "🏠🎊フルハウス🎊🏠"
        Flush -> "✨🌊フラッシュ🌊✨"
        Straight -> "🎢🔥ストレート🔥🎢"
        ThreeOfAKind -> "🎯🎯スリーカード🎯🎯"
        TwoPair -> "✌️ツーペア✌️"
        JacksOrBetter -> "🅹ワンペア🅹"

detectPorkerHand : List Card -> Maybe PorkerHand
detectPorkerHand hands =
    detectRoyalFlush hands
        |> orElse (detectStraightFlush hands)
    --    |> orElse (detectFourOfAKind hands)
        |> orElse (detectFullHouse hands)
        |> orElse (detectFlush hands)
        |> orElse (detectStraight hands)
        |> orElse (detectThreeOfAKind hands)
        |> orElse (detectTwoPair hands)
        |> orElse (detectJacksOrBetter hands)

orElse : Maybe a -> Maybe a -> Maybe a
orElse maybe1 maybe2 =
    case maybe2 of
        Just _ -> maybe2
        Nothing -> maybe1

detectRoyalFlush : List Card -> Maybe PorkerHand
detectRoyalFlush hands =
    case List.head hands of
        Nothing -> Nothing
        Just (Card topSuit _) ->
            let
                (_, isAllSuitsSame) =
                    List.foldl (\(Card nowSuit _) (prevSuit, accum) -> (nowSuit, accum && prevSuit == nowSuit))
                        (topSuit, True)
                        hands
                sortedRanks =
                    hands |> List.map (\(Card suit rank) -> rank) |> List.sort
            in
                if isAllSuitsSame && sortedRanks == [1, 10, 11, 12, 13] then
                    Just RoyalFlush
                else
                    Nothing

detectStraightFlush hands =
    if detectFlush hands /= Nothing && detectStraight hands /= Nothing then
        Just StraightFlush
    else
        Nothing

detectFlush hands =
    case hands of
        (Card firstSuit _) :: rest ->
            if List.all (\(Card suit _) -> suit == firstSuit) rest then
                Just Flush
            else
                Nothing

        [] ->
            Nothing

detectStraight hands =
    let
        ranksSorted =
            hands
                |> List.map (\(Card _ rank) -> rank)
                |> List.map (\r -> if r == 1 then 14 else r)
                |> List.sort
        
        ranksDelta =
            zip2 ranksSorted (ranksSorted |> List.drop 1)
                |> List.map (\( a, b ) -> b - a)
    in
        if ranksDelta == [1, 1, 1, 1] then
            Just Straight
        else
            Nothing

getCardinality hands = 
  let 
    rankList = List.map (\(Card suit rank) -> rank) hands
    uniqRankList=rankList |> Set.fromList |> Set.toList
  in
     uniqRankList
         |> List.map (\x -> List.filter (\y -> x==y) rankList |> List.length )
         |> List.sort

detectFullHouse hands =
  if getCardinality hands == [2,3] then
    Just FullHouse
  else 
    Nothing

detectTwoPair  hands =
  if getCardinality hands == [1,2,2] then
    Just TwoPair
  else 
    Nothing

detectThreeOfAKind hands =
  if getCardinality hands == [1,1,3] then
    Just ThreeOfAKind
  else 
    Nothing

cardToComparable : Card -> Int
cardToComparable (Card suit rank) =
    let
        suitNum = case suit of
            Spade -> 100
            Diamond -> 200
            Heart -> 300
            Club -> 400
    in
        suitNum + rank

detectJacksOrBetter : List Card -> Maybe PorkerHand
detectJacksOrBetter hands =
    let
        set = hands |> List.map cardToComparable |> Set.fromList
    in
        if Set.size set == 4 then
            Just JacksOrBetter
        else
            Nothing



------------
-- RANDOM --
------------

shuffle : List a -> Random.Generator (List a)
shuffle list =
    shuffleHelp list []

shuffleHelp : List a -> List a -> Random.Generator (List a)
shuffleHelp rest result =
    case rest of
        [] ->
            Random.constant result
        _ ->
            Random.int 0 (List.length rest - 1)
                |> Random.andThen (\idx ->
                    case pick idx rest of
                        Nothing ->  -- never happen
                            Random.constant []
                        Just ( x, xs ) ->
                            shuffleHelp xs (x :: result)
                )


-------------
-- UTILITY --
-------------

pick : Int -> List a -> Maybe ( a, List a )
pick idx xs =
    case ( idx, xs ) of
        ( 0, x :: rest ) ->
            Just ( x, rest )

        ( _, x :: rest ) ->
            pick (idx - 1) rest
                |> Maybe.map (\( y, ys ) -> ( y, x :: ys ))

        _ ->
            Nothing

zip2 : List a -> List b -> List ( a, b )
zip2 =
  List.map2 Tuple.pair

zip3 : List a -> List b -> List c -> List ( a, b, c )
zip3 listA listB listC =
    List.map3 (\a b c -> ( a, b, c )) listA listB listC
```
:::
