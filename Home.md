# イベント情報を取得する EventGetter の備忘録
開発段階においていろいろハマったことなどをメモしておきます。

## (1)HTTP STATUS が 502/504 で返ってきた
* 最初に作った時に DoorKeeper や Connpass の API を実行したらなぜか HTTP STATUS が 502 や 504 で返ってきた。
* 原因は Java のソースが MS932 のエンコードになっていたため。Windows 端末で最初に作ったからかもしれぬ。
* 現在は UTF-8 になって正しく動作します。

## (2)macOS Sterra + Eclipse でのコマンドライン引数の日本語文字化け
* 自宅の mac で Eclipse からコマンドライン引数で「松江」の文字を引数に指定したら検索できていなかったので，調べてみたらコマンドライン引数から受け取ったキーワードが「??」になっていた。
* どうやら macOS 版の Eclipse のバグのようで結構情報があった。
  * [Macのeclipseでコマンドライン引数が文字化け](http://starzero.hatenablog.com/entry/20100902/1283438762)
  * ただ，上記情報は少し古いのか Eclipse の eclipse.ini ファイルを編集するようになっているが，Mars.2 くらいのバージョンになると elicpse.ini がなくて Info.plist になっているので単純に書けない。
  * そこでコマンドラインから以下のように実行した。
    ```
    $> Eclipse.app/Contents/MacOS/eclipse -Dfile.encoding=UTF-8
    ```
  * 毎回コマンドラインから実行するのが大変であればシェルとかを書く。

## (3)JSONIC vs Jackson
* Ruby とか Python だと比較的簡単に JSON が扱えて便利便利なのだが，Java は標準では JSON を扱うのが難しい。
* 外部のライブラリを導入することにした。まあ仕方ない。
* 調べてみたら JSONIC というのと Jackson というのが出てきた。Jackson の方が比較的使われているようだったが，なぜか公式のサイトへアクセスできなかったため JSONIC を採用した。消極的だが仕方ない。