Welcome to the ISUCON-Training wiki!

# What is ISUCON

# Previous ISUCON links
#### Github
- https://github.com/isucon

#### 環境構築

- VagrantFile for isucon
https://github.com/matsuu/vagrant-isucon
- Ubuntu環境設定
- https://github.com/matsuu/ansible-isucon

#### tcpdump と pt-query-digest
- tcpdump と pt-query-digest http://qiita.com/isaoshimizu/items/805413c05f81dc36b95c

- 早い方法 
```
# mysql コンソール
set global slow_query_log = 1
set global log_query_time = 0
set global slow_query_log_file = "/tmp/slow.log"

#ベンチマーク実行
pt-query-digest /tmp/slow.log


# 戻る時
service mysqld restart


```
#### slow log query　(mysqldumpslow)
- http://masayuki14.hatenablog.com/entry/20120704/1341360260

#### strace 

#### Command

サーバの負荷をみる 
- top - 全体の負荷 
- iftop - ネットワーク 
- iotop - disk io 
- dstat • などなど。使い慣れた物を使う

#### 時間がなければ、
- これで遅いqueryでます。
SHOW FULL PROCESSLIST\G

#### ログ分析

- https://github.com/tagomoris/Apache-Log-Parser

- https://github.com/matsuu/kataribe

#### Tunning Nginx
- https://www.nginx.com/blog/tuning-nginx/
- nginx tuning: Chỉ biết mấy cái đơn giảnphần này hơi nhiều cần luyện thêm.
 - keep-alive, sendfile, proxy_buffers, cache
 - gzip compress http://qiita.com/ukitazume/items/fff67c15da7b81cfa6ac

#### Memcached Tuning
- https://libraries.io/github/f110/mctop

#### secondary index and primary index
If possible, use primary index

#### N+1 Problem
- http://ruby-rails.hatenadiary.com/entry/20141108/1415418367

#### SlideShare

- http://www.slideshare.net/kazeburo/isucon-yapcasia-tokyo-2015?ref=http://yapcasia.org/2015/talk/show/86ebd212-fab3-11e4-8f5a-8ab37d574c3a

#### Blog

- http://tagomoris.hatenablog.com/

- http://qiita.com/cubicdaiya

- http://yapcasia.org/2015/talk/show/86ebd212-fab3-11e4-8f5a-8ab37d574c3a

- http://tagomoris.hatenablog.com/entry/20131111/1384129361 

- http://tagomoris.hatenablog.com/entry/20141110/1415592196
# MISC
