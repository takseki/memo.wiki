# パーティションを拡張する
GParted Live CD の ISO をダウンロードする。

仮想マシンの編集で、CD に ISO ファイルを指定し、「起動時に接続する」をチェックする。

さらに、CD で起動するには、BIOSで起動優先順位を CD-ROM > HDD の順に変更する必要がある。
BIOS の開き方は別の項目を参考。

GParted での具体的な手順は以下を参考。
* http://linuxmint.cocolog-nifty.com/blog/2015/02/gparted-1558.html

# BIOSを開く
「Power On」ボタンを押した後、直ちに仮想マシン画面をクリックして、VMWareの仮想BIOSの初期画面(Startingと出ている画面)で「F2」キーを押して、Boot Menu画面を出します。

速すぎて[F2]キーを押すのが間に合わないという場合、.vmx（構成ファイル）へ以下を追加する。

* 5秒 (5000ミリ秒) 待つ

`bios.bootDelay = "5000"`

* 必ずBIOSメニューに入る

`bios.forceSetupOnce = "TRUE"`
