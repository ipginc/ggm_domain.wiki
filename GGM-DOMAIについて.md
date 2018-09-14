# 概要
GGM WEBサービス共通のドメイン情報を定義します。

# 環境構築
プロジェクト内のDockerfileで実行環境を構築できます。

## Dockerのinstall

[mac](https://qiita.com/kurkuru/items/127fa99ef5b2f0288b81)

[windows](https://qiita.com/Ogaaaan/items/99fe54f052ca450889f7)
※windows10はpro以上にアップグレード要

## ECRへのログイン
[ECRへのログイン処理を実行後、下記のコマンドを参考にしてコンテナを作成して下さい。](https://github.com/ipginc/DockerFiles/wiki)

## コンテナ作成

```
# 初回のみ
$> docker pull 616413288045.dkr.ecr.ap-northeast-1.amazonaws.com/ggm_domain
$> docker run --name ggm_domain -v /{実行環境のフルパス}/:/workdir/ -it 616413288045.dkr.ecr.ap-northeast-1.amazonaws.com/ggm_domain bin/bash
# 2回目
$> docker start ggm_domain
$> docker attach ggm_domain
[root@xxxxxxx /]# cd /workdir
[root@xxxxxxx /]# bundle install（初回 or gemが追加の場合）
[root@xxxxxxx /]# bundle exec rspec
```


