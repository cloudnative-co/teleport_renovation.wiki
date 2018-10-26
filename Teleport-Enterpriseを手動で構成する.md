# 工程
1. Teleport Enterprise Demoを申請する
1. モジュール類の取得
1. Auth/Proxyの構成
1. Nodeの追加
1. Trusted Clusterの構成

# 1. Teleport Enterprise Demoを申請する
[こちらのページ](https://gravitational.com/demo)から申請します。

# 2. モジュール類の取得
## 2-1. モジュールファイルの取得
ソースコードは、[こちらのページ](https://github.com/gravitational/teleport/releases)からダウンロードできます。
バイナリバッケージは、`https://get.gravitational.com/teleport/{{teleport_version}}/teleport-ent-v{{teleport_version}}-linux-amd64-bin.tar.gz`のURLから取得できます。
* [v3.0.1](https://get.gravitational.com/teleport/3.0.1/teleport-ent-v3.0.1-linux-amd64-bin.tar.gz)
## 2-2. License.pemの取得
Teleport Enterprise Demoの申請によって払い出された管理ページからダウンロードできます。

# 3. Auth/Proxyの構成
本項では、Auth機能とProxy機能を同居させたサーバの構成について記載します。
ログは、DynamoDBとs3に出力する方式とします。
## 3-1. インスタンス要件
Publicサブネットにインスタンスを起動します。

利用AMI
* debian-stretch-hvm-x86_64-gp2-2018-08-14-82175-572488bb-fc09-4638-8628-e1e1d26436f4-ami-00bbb68c7e6ca73ce.4 (ami-0b47ed98608f1b8a4)

## 3-2. IAMポリシーの作成
IAMポリシーのリンクを貼る

## 3-3. インスタンスプロファイルの作成とアタッチ
インスタンスプロファイルを作成し、3-2で作成したIAMポリシーをアタッチする。

3-1で作成したインスタンスにアタッチする。

## 3-4. モジュールを配置する
2-1でダウンロードしたモジュールをインスタンスに配置する
```
$ cd /tmp/
$ curl -O https://get.gravitational.com/teleport/3.0.1/teleport-ent-v3.0.1-linux-amd64-bin.tar.gz
$ tar zxvf /tmp/teleport-ent-v3.0.1-linux-amd64-bin.tar.gz
$ sudo cp teleport-ent/teleport /usr/local/bin/
$ sudo cp teleport-ent/tctl /usr/local/bin/
```

# 4. Nodeの追加
# 5. Trusted Clusterの構成