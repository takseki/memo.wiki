##  ドメイン参加しているPCでCygwinのファイルアクセスが遅い

$ mkpasswd -l -c > /etc/passwd
$ mkgroup -l -c > /etc/group

/etc/nsswitch.conf を編集
passwd: files
group: files