
latexmkとかに関するメモ。vscodeで使うことを前提にしている。

ググってもわからないときはターミナルで以下のコマンドを打つ。

- ヘルプ：`platex -help` ,   `latexmk -help`
- リファレンス： `texdoc latexmk`



多分、いろいろと間違って解釈してるところもあるので注意。



## 復習

### latexmk とは？

コマンド一発でtexファイルからpdfを作成してくれる、texliveに付属されているperlスクリプト。

例えば、最低でも

```bash
$ platex test.tex
$ dvipdfmx test.dvi
```

と打たなければいけないところを

```bash
$ latexmk test.tex
```

と打つだけでpdfができあがる。さらに、設定ファイル`.latexmkrc`にoptionとかを書いておけば、それも反映してくれる。また、出来上がったpdfを自動でviewerで開いたり、ソースに変更がある度に自動でタイプセットしたりすることもできる。

それらの詳細はここでは書かない。



### vscodeでのlatex環境構築手順

1. パソコンを買う。
2. texliveをインストールするなどして、tex環境を構築する。
3. vscodeをインストール。
4. vscodeに拡張機能 `LaTeX Workshop` をインストール。
5. <kbd>cmd</kbd> +<kbd>,</kbd> (or <kbd>ctrl</kbd> +<kbd>,</kbd>)でvscodeの設定を開く。
6. 右上にある `{}` を押して `settings.json` を開く。
7. `settings.json`に以下のコードをコピペする。
   - 注意：既に何か設定が書いてある場合はカンマ`,`で区切る。

```js
"latex-workshop.latex.tools": [
  {
    "name": "latexmk",
    "command": "latexmk",
    "args": [
      "-e",
      "$latex = q/ platex %O -synctex=1 -interaction=nonstopmode -file-line-error -halt-on-error -shell-escape %S /",
      "-e",
      "$bibtex = q/ pbibtex %O %B /",
      "-e",
      "$biber = q/ biber %O --bblencoding=utf8 -u -U --output_safechars %B /",
      "-e",
      "$makeindex = q/ pmendex %O -o %D %S /",
      "-e",
      "$dvipdf = q/ dvipdfmx %O -o %D %S /",
      "-norc",
      "-pdfdvi",
      "%DOC%",
      "-e",
      "$ENV{'TEXINPUTS'} = './sty/:' . '../sty/:' . $ENV{'TEXINPUTS'}"
    ]
  }
],
"latex-workshop.latex.autoClean.run": "onBuilt",
"latex-workshop.latex.clean.fileTypes": [
  "*.aux", "*.toc",
  "*.log", "*.dvi",
  // "*.synctex.gz",
  "*.fdb_latexmk", "*.fls", // latexmk
  "*.nav", "*.snm" // beamer
],
// syntax coloring
"files.associations": {
  "*.sty": "latex" // default is "tex"
},
```



## 上のコードの解説

### はじめに

- まずは普通にターミナルから`platex`や`latexmk`の実行を経験しておいてほしい。（texworksとかを使わずに）
- 多分、先日slackかどこかにupしたlatexの環境設定（tex4tex.pdf）にその方法が書いてあったと思うので読んでおいてね。



### 基本的なこと

- vscodeの拡張機能の設定は `json` で書かれている。
- `latexmk` は`perl`で動いている。



### `latex-workshop.latex.tools` の中の話

- まずは`json`の話だが、`"name"`が呼ばれたら`"latexmk"`が、`"args"`が呼ばれたら`[......]`が引き渡されるみたいな感じ。配列？　オブジェクト？　よくわからんけどそんな感じ。

- `"$latex = q/ platex ... /"`とかの`""`で囲まれた中身は`perl` で書かれている。`q/ /`の中身は`latexmk`の設定で、`.latexmkrc`に書いたものと同じ。

- `q/文字列/`は`perl`のコマンドで、`'文字列'`というシングルクオーテーションで中の文字列を囲むという意味。
  - 補足だが、`qq/文字列/`とすればダブルクオーテーション`"文字列"`という意味になる。シングルとダブルでは、中の変数を展開するかしないかという違いがある。
  - `q//`は、`q()` ,  `q{}` ,  `q[]` ,  `q<>`とか書いても同じ意味。
  
- `latexmk`のコマンドの説明：

  - `$latex = q/ platex .../` は、`latex`は`platex`を用いてタイプセットするという意味。`platex`を`uplatex`に書き換えれば、`uplatex`でタイプセットすることになる。`bibtex`とかも同様。

  - `-e`は何か（よくわからない）を初期化するという`latexmk`のoption。とりあえず連打してある。

  - `%O`などは`latexmk`で展開できる変数：

    | 変数名 | 展開 |
    | ---- | ---- |
    |   `%O`   |   `latexmk`のオプション（e.g. `-c`とか `-pvc`とか）   |
    |   `%S`   |   入力ファイル名（e.g.`hoge.tex`）   |
    |   `%D`   |   出力ファイル名（e.g. `hoge.pdf`）   |
    |   `%B`   |   出力ファイル名から拡張子を外した部分（e.g. `hoge`）   |
    
  - あとはよくわからないけど、リファレンスによればそういうことらしい：

    | option名  | 説明                                                         |
    | --------- | ------------------------------------------------------------ |
    | `-norc`   | Turn off the automatic reading of initialization (rc) files. |
    | `-pdfdvi` | Generate pdf version of document from the dvi file, by default using dvipdf. |

  - `%DOC%`はソースのパスに変換するらしい。

- `platex`のオプション：

  | option名                   | 説明                                                      |
  | -------------------------- | --------------------------------------------------------- |
  | `-synctex=1`               | SyncTeXを有効にする（`*.synctex.gz`を生成）。             |
  | `-interaction=nonstopmode` | エラーが出たときにユーザに尋ねない。                      |
  | `-file-line-error`         | エラーメッセージのstyleが変わるらしい。（よくわからない） |
  | `-halt-on-error`           | 最初のエラーが出た時点で処理を止める。                    |
  | `-shell-escape`            | シェルコマンドが使えるようになる。                        |

- 最後の行の `$ENV{'TEXINPUTS'} = './sty/:' . '../sty/:' . $ENV{'TEXINPUTS'}`
  - フォルダに入れたstyファイルも読み込めるようにした。
  - はじめの `'./sty/:'` は、`main.tex` から見てのstyディレクトリの相対パス。
  - ふたつめの `'../sty/:'` は `tex/*.tex` から見てのstyディレクトリの相対パス。
  - `''` と `''` の間に打ってある `.` は文字連結のコマンド（perl）。


### `latex-workshop.latex.autoClean.run`

- `"onBuilt"`にしておくと、タイプセットする度に指定した拡張子のファイルを自動で削除する。
- `*.tex`と`*.pdf`以外は不要なので消してしまおう。
  - 上の設定では`*.synctex.gz`（SyncTeXのためのファイル）は残している。




### `latex-workshop.latex.clean.fileTypes`

- ここに消したいファイルの拡張子をカンマ区切りで並べて書く。
- 上の設定ではとりあえず最小限しか書いてないので、必要であれば適宜追加しよう。




### `files.associations`

- defaultでは`*.sty`のシンタックスハイライトが`"tex"`になっていたので`"latex"`に変更しただけ。




## 参考

- latexmk

  - https://github.com/PMOB/study-tex/blob/master/Tips/latexmk.md
    - wikiにもtexのことが書いてある。
  - [Latexmkから学ぶPDF化までの処理の流れ - qiita](https://qiita.com/Rumisbern/items/d9de41823aa46d5f05a8)
  - [latexmk設定メモ - Hatena Blog](https://qnighy.hatenablog.com/entry/2016/02/04/131601)

- perl

  - [スゲい簡単なPerl入門 10th Day: 演算子: qwとかqqとかqとか - qiita](https://qiita.com/colorrabbit/items/ef7d56921e456093bdd0)

- LaTeX Workshop

  - [wiki](https://github.com/James-Yu/LaTeX-Workshop/wiki)

