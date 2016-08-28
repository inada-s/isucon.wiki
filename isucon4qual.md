初期スコア
```
14:10:20 type:info	message:launch benchmarker
14:10:20 type:warning	message:Result not sent to server because API key is not set
14:10:20 type:info	message:init environment
14:10:27 type:info	message:run benchmark workload: 1
14:11:27 type:info	message:finish benchmark workload: 1
14:11:32 type:info	message:check banned ips and locked users report
14:11:52 type:report	count:banned ips	value:1
14:11:52 type:report	count:locked users	value:2550
14:11:52 type:info	message:Result not sent to server because API key is not set
14:11:52 type:score	success:5730	fail:0	score:1238
```

go実装に切り替え
```
[isucon@ip-10-0-1-151 ~]$ ./benchmarker bench
14:48:52 type:info	message:launch benchmarker
14:48:52 type:warning	message:Result not sent to server because API key is not set
14:48:52 type:info	message:init environment
14:48:58 type:info	message:run benchmark workload: 1
14:49:58 type:info	message:finish benchmark workload: 1
14:50:03 type:info	message:check banned ips and locked users report
14:50:23 type:report	count:banned ips	value:9
14:50:23 type:report	count:locked users	value:2568
14:50:23 type:info	message:Result not sent to server because API key is not set
14:50:23 type:score	success:7470	fail:0	score:1614
```

プロファイルとったりした
```
16:01:22 type:info	message:launch benchmarker
16:01:22 type:warning	message:Result not sent to server because API key is not set
16:01:22 type:info	message:init environment
16:01:30 type:info	message:run benchmark workload: 1
16:02:30 type:info	message:finish benchmark workload: 1
16:02:35 type:info	message:check banned ips and locked users report
16:02:55 type:report	count:banned ips	value:4
16:02:55 type:report	count:locked users	value:2568
16:02:55 type:info	message:Result not sent to server because API key is not set
16:02:55 type:score	success:6790	fail:0	score:1467
```

nginxから静的ファイル返す
```
16:54:34 type:info	message:launch benchmarker
16:54:34 type:warning	message:Result not sent to server because API key is not set
16:54:34 type:info	message:init environment
16:54:41 type:info	message:run benchmark workload: 1
16:55:41 type:info	message:finish benchmark workload: 1
16:55:46 type:info	message:check banned ips and locked users report
16:56:06 type:report	count:banned ips	value:6
16:56:06 type:report	count:locked users	value:2574
16:56:06 type:info	message:Result not sent to server because API key is not set
16:56:06 type:score	success:7870	fail:0	score:1700
```

sysctlの設定
```
16:57:17 type:info	message:launch benchmarker
16:57:17 type:warning	message:Result not sent to server because API key is not set
16:57:17 type:info	message:init environment
16:57:24 type:info	message:run benchmark workload: 1
16:58:24 type:info	message:finish benchmark workload: 1
16:58:29 type:info	message:check banned ips and locked users report
16:58:49 type:report	count:banned ips	value:12
16:58:49 type:report	count:locked users	value:2583
16:58:49 type:info	message:Result not sent to server because API key is not set
16:58:49 type:score	success:7900	fail:0	score:1707
```

login_logのオンメモリ化
```
18:17:13 type:info      message:launch benchmarker
18:17:13 type:warning   message:Result not sent to server because API key is not set
18:17:13 type:info      message:init environment
18:17:18 type:info      message:run benchmark workload: 1
18:18:18 type:info      message:finish benchmark workload: 1
18:18:23 type:info      message:check banned ips and locked users report
18:18:49 type:report    count:banned ips        value:288
18:18:49 type:report    count:locked users      value:3269
18:18:49 type:info      message:Result not sent to server because API key is not set
18:18:49 type:score     success:72600   fail:0  score:15682
```

Userのオンメモリ化
```
18:43:57 type:info      message:launch benchmarker
18:43:57 type:warning   message:Result not sent to server because API key is not set
18:43:57 type:info      message:init environment
18:44:03 type:info      message:run benchmark workload: 1
18:45:03 type:info      message:finish benchmark workload: 1
18:45:08 type:info      message:check banned ips and locked users report
18:45:34 type:report    count:banned ips        value:318
18:45:34 type:report    count:locked users      value:3250
18:45:34 type:info      message:Result not sent to server because API key is not set
18:45:34 type:score     success:75330   fail:0  score:16272
```

GOMAXPROCS=3 and workload 8
```
18:49:09 type:info      message:launch benchmarker
18:49:09 type:warning   message:Result not sent to server because API key is not set
18:49:09 type:info      message:init environment
18:49:15 type:info      message:run benchmark workload: 8
18:50:15 type:info      message:finish benchmark workload: 8
18:50:20 type:info      message:check banned ips and locked users report
18:50:53 type:report    count:banned ips        value:514
18:50:53 type:report    count:locked users      value:3910
18:50:53 type:info      message:Result not sent to server because API key is not set
18:50:53 type:score     success:139530  fail:0  score:30143
```

GOCG=1000
```
18:55:59 type:info      message:launch benchmarker
18:55:59 type:warning   message:Result not sent to server because API key is not set
18:55:59 type:info      message:init environment
18:56:04 type:info      message:run benchmark workload: 8
18:57:04 type:info      message:finish benchmark workload: 8
18:57:09 type:info      message:check banned ips and locked users report
18:57:45 type:report    count:banned ips        value:519
18:57:45 type:report    count:locked users      value:4182
18:57:45 type:info      message:Result not sent to server because API key is not set
18:57:45 type:score     success:165370  fail:0  score:35723
```

fasthttp + sessionのオンメモリ化 + テンプレートエンジン撲滅
```
20:03:42 type:info      message:launch benchmarker
20:03:42 type:warning   message:Result not sent to server because API key is not set
20:03:42 type:info      message:init environment
20:03:48 type:info      message:run benchmark workload: 8
20:04:48 type:info      message:finish benchmark workload: 8
20:04:53 type:info      message:check banned ips and locked users report
20:05:52 type:report    count:banned ips        value:1144
20:05:52 type:report    count:locked users      value:5703
20:05:52 type:fail      reason:Missmatch banned IPs     message:Report checking is failed. Do not send score.
20:05:52 type:score     success:316740  fail:0  score:68419
```

GOGC=off
```
20:18:19 type:info      message:launch benchmarker
20:18:19 type:warning   message:Result not sent to server because API key is not set
20:18:19 type:info      message:init environment
20:18:26 type:info      message:run benchmark workload: 8
20:19:26 type:info      message:finish benchmark workload: 8
20:19:31 type:info      message:check banned ips and locked users report
20:20:31 type:fail      reason:Request cancelled because benchmark finished (1min)      message:Report checking is failed. Do not send score.
20:20:31 type:score     success:330480  fail:0  score:71387
```
あれ、一個前からbannedipバグっている.

login_logにテキトウにindex貼ったら早くなった。
```
20:30:22 type:info      message:launch benchmarker
20:30:22 type:warning   message:Result not sent to server because API key is not set
20:30:22 type:info      message:init environment
20:30:28 type:info      message:run benchmark workload: 8
20:31:29 type:info      message:finish benchmark workload: 8
20:31:34 type:info      message:check banned ips and locked users report
20:31:36 type:report    count:banned ips        value:1206
20:31:36 type:report    count:locked users      value:5857
20:31:37 type:info      message:Result not sent to server because API key is not set
20:31:37 type:score     success:325240  fail:0  score:70256
```

http://nihen.hatenablog.com/entry/2014/10/01/092938
を読んだ.  
cssのリンクを削除. ありかよこんなの..
```
20:46:55 type:info      message:launch benchmarker
20:46:55 type:warning   message:Result not sent to server because API key is not set
20:46:55 type:info      message:init environment
20:47:01 type:info      message:run benchmark workload: 8
20:48:01 type:info      message:finish benchmark workload: 8
20:48:06 type:info      message:check banned ips and locked users report
20:48:10 type:report    count:banned ips        value:2458
20:48:10 type:report    count:locked users      value:8603
20:48:12 type:info      message:Result not sent to server because API key is not set
20:48:12 type:score     success:236740  fail:0  score:120740
```

nginxのアクセスログを切る.
```
21:12:12 type:info      message:launch benchmarker
21:12:12 type:warning   message:Result not sent to server because API key is not set
21:12:12 type:info      message:init environment
21:12:18 type:info      message:run benchmark workload: 8
21:13:18 type:info      message:finish benchmark workload: 8
21:13:23 type:info      message:check banned ips and locked users report
21:13:28 type:report    count:banned ips        value:2730
21:13:28 type:report    count:locked users      value:9530
21:13:30 type:info      message:Result not sent to server because API key is not set
21:13:30 type:score     success:273956  fail:0  score:139721
```

一旦おしまい。