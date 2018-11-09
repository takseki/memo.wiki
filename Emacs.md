## タブをスペースに変換する (untabify)
Emacs だと M-x untabify でタブをスペースに変換してくれる。タブ幅・桁は見た目通りに。対象はリージョン（選択範囲）内なので、全体にかけたい場合は、C-x h で全選択してから M-x untabify する。

## 行末のスペースを削除する (delete-trailing-whitespace)
To remove trailing whitespace from the entire buffer, use any of the following:

* ‘M-x delete-trailing-whitespace’ (GnuEmacs version 21 or later). 

You can put this in ‘before-save-hook’ to ensure that your files have no trailing whitespace:

`        (add-hook 'before-save-hook 'delete-trailing-whitespace)`

or you can add this hook locally for particular mode:

`        (add-hook 'c-mode-hook`
                `(lambda () (add-to-list 'write-file-functions 'delete-trailing-whitespace)))`
