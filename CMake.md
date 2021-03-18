## target_link_libraries の属性 (public, private, interface)

public, private, interface が示すのはターゲットを生成するのに必要な依存性の範囲。

* private : ターゲットそのものの生成に必要である (ターゲットの利用者には必要ない)
* interface : ターゲットを利用する側で必要である (ターゲットそのものの生成には必要ない)
* public : ターゲット自体の生成にも必要だし、利用する側にも必要

これらの使い分けを見極めるには、上記のように、ソースファイルで利用しているのか、ヘッダファイルで利用しているのか、両方で利用しているのか、が決め手になる。 
[参考](https://stackoverflow.com/questions/26037954/cmake-target-link-libraries-interface-dependencies)

* private : ソースファイル（非公開ヘッダファイルを含む）でのみ使用
* interface : 公開ヘッダファイルでのみ使用
* public : ソース、公開ヘッダファイルの両方で使用

一方、リンク依存性だけ考えると、static か shared library かでこれらを使い分ける必要が出てくる。
[参考](https://qiita.com/chapuni/items/7ddffb46fa327c5bef43)

あるライブラリが別のライブラリに依存している状況を考える。
ヘッダファイルでは使用していなくて、ソースファイルだけで使用していると仮定する。
この場合、上記の原則に従えば、private 依存性である。しかし、static link するときの依存性を考えると、interface 依存性になる。

* static library : 途中のライブラリではリンクする必要はなく、実行ファイルでリンクすればよい。つまり interface 依存性。
* shared library : ライブラリを作る時点でリンクし、実行ファイルではリンクしなくて良い。つまり private 依存性。

しかし、そもそも static か shared library かで依存性の推移を変えるのがなぜか、という点は上記の記事では分からない。以下の記事に書かれている。
* http://www.kaizou.org/2015/01/linux-libraries.html
