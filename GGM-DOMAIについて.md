# 概要
GGM WEBサービス共通のドメイン情報を定義します。

# 環境構築
プロジェクト内のDockerfileで実行環境を構築できます。

Dockerのinstall

[mac](https://qiita.com/kurkuru/items/127fa99ef5b2f0288b81)

[windows](https://qiita.com/Ogaaaan/items/99fe54f052ca450889f7)
※windows10はpro以上にアップグレード要

初回: dockerコンテナの作成
```
$> docker build -t ggm/ggm_domain .
$> docker run --name ggm_domain -v /{実行環境のフルパス}/:/workdir/ -it 616413288045.dkr.ecr.ap-northeast-1.amazonaws.com/ggm_domain bin/bash
[root@xxxxxxx /]# cd /workdir
[root@xxxxxxx /]# bundle install
[root@xxxxxxx /]# bundle exec rspec
```

2回目以降:  

exitで終了した場合は、```docker start 〜``` 実行

ctl+C、ctl+Q で終了した場合はattachからで実行可能
```
$> docker start ggm_domain
$> docker attach ggm_domain
[root@xxxxxxx /]# cd /workdir
[root@xxxxxxx /]# bundle exec rspec
```


