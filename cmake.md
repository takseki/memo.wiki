## target_link_libraries の属性 (public, private, interface)

https://stackoverflow.com/questions/26037954/cmake-target-link-libraries-interface-dependencies

> If you are creating a shared library and your source cpp files #include the headers of another library (Say, QtNetwork for example), but your header files don't include QtNetwork headers, then QtNetwork is a PRIVATE dependency.

> If your source files and your headers include the headers of another library, then it is a PUBLIC dependency.

> If your header files but not your source files include the headers of another library, then it is an INTERFACE dependency.

public, private, interface は依存性の推移の仕方が変わるのである。

static か shared library かでこれらを使い分ける必要があることが以下に書かれている。
* https://qiita.com/chapuni/items/7ddffb46fa327c5bef43

しかし、そもそも static か shared library かで依存性の推移を変えるのがなぜか、という点は上記の記事では分からない。以下の記事に書かれている。
* http://www.kaizou.org/2015/01/linux-libraries.html
