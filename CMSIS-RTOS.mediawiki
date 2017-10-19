CMSIS-RTOS API, STM32 4.22.0 の FreeRTOS ベースでの実装を前提とする。

== メッセージキュー ==
osMessage に入れられるのは int か ポインタのみ。

FreeRTOS の場合、構造体などを実体コピーで入れることができるが CMSIS ではそのインターフェースは用意されていない。
なので、ポインタ渡しにして、osPoolなどでメモリ実体を管理しないといけない。

osMailの場合、osPoolを内部に含んだosMessageのようになっている。

== osSignal ==
osSignalWait は本来は指定したシグナルを AND で待つ仕様であるが、STM32では FreeRTOS の Direct Dask Notification を使って実装されている。
これだと uint_32 のすべてのビットフラグを OR で待っていることになる。
osSignalWait の引数に与えているシグナルは、wait解除後にクリアされるシグナルとなっている。
