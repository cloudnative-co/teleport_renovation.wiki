# はじめに
本稿は、Teleport Enterpriseを用いて、Teleport Cluster(Auth/proxy,Nodeの最低限の集合体)を最低限のサーバーで構成する手順である。
推奨構成としては、マイクロサービスとして構成しているため、複数台に分ける構成となる。

本手順を実行することで、以下のような構成が作成できる。
* DynamoDBとs3は、Auth/proxyが起動するタイミングで作成されるので、事前に用意しておく必要はない

![Teleport-minimum.png](https://github.com/cloudnative-co/teleport_renovation/blob/master/Picture/Teleport-minimum.png)

# 前提
本手順を行うに際して、以下前提を満たすこと

* Teleport Clusterを配置するVPC,サブネットが構成済みであること
* Protectedサブネットは、NAT Gatewayにルーティングされる等して、インターネットへ疎通可能な状態になっていること

# 工程
1. Teleport Enterprise Demoを申請する
1. モジュール類の取得
1. Auth/Proxyの構成
1. Nodeの追加

# 1. Teleport Enterprise Demoを申請する
[こちらのページ](https://gravitational.com/demo)から申請する。

# 2. モジュール類の取得
## 2-1. モジュールファイルの取得
ソースコードは、[こちらのページ](https://github.com/gravitational/teleport/releases)からダウンロードできる。

バイナリバッケージは、`https://get.gravitational.com/teleport/{{teleport_version}}/teleport-ent-v{{teleport_version}}-linux-amd64-bin.tar.gz`のURLから取得できる。
* [v3.0.1](https://get.gravitational.com/teleport/3.0.1/teleport-ent-v3.0.1-linux-amd64-bin.tar.gz)
## 2-2. license.pemの取得
Teleport Enterprise Demoの申請によって払い出された管理ページからダウンロードできる。
[Teleport Demo](https://gravitational.com/teleport/demo/)

# 3. Auth/Proxyの構成
本項では、Auth機能とProxy機能を同居させたサーバの構成について記載する。
DynamoDBをKVSとして、コンソールの録画データなどはS3に出力する方式とする。

## 3-0. 事前準備
事前に以下を用意しておくこと。

- ドメインの取得とRoute53での管理
- Auth/Proxy用のAレコード設定
- Auth/Proxy用のAレコードに対応した、SSL証明書(cert.pem)
- SSL証明書のCSRを作成するのに用いた秘密鍵(private.pem)

## 3-1. インスタンス要件
Publicサブネットにインスタンスを起動する。

利用AMI
* debian-stretch-hvm-x86_64-gp2-2018-08-14-82175-572488bb-fc09-4638-8628-e1e1d26436f4-ami-00bbb68c7e6ca73ce.4 (ami-0b47ed98608f1b8a4)

## 3-2. IAMポリシーの作成
[こちら](https://github.com/cloudnative-co/teleport_renovation/tree/master/manual-deploy/iam)の各ポリシードキュメントを参考にIAMポリシーを作成する。

以下は、実際に構成する環境に合わせて編集する箇所です。

* REGION
* AWS-ACCOUT-ID
* KEY-ID

## 3-3. インスタンスプロファイルの作成とアタッチ
インスタンスプロファイルを作成し、3-2で作成したIAMポリシーのうち、`teleport-auth-`と`teleport-proxy-`のプレフィックスがついているIAMポリシーをアタッチする。

3-1で作成したインスタンスにアタッチする。

## 3-4. セキュリティグループの設定
各ポートの用途は[こちら](https://gravitational.com/teleport/docs/admin-guide/#ports)を確認
### Inbound
| ポート | Source |
----|---- 
| ３０２５ | Nodeサーバ |
| ３０２３ | 利用者IP |
| ３０８０ | 利用者IP |
| ３０８０ | Trusted Clusterに参加してくるProxyサーバのIP |

## 3-5. モジュールを配置する
2-1でダウンロードしたモジュールをインスタンスに配置する
```
$ cd /tmp/
$ curl -O https://get.gravitational.com/teleport/3.0.1/teleport-ent-v3.0.1-linux-amd64-bin.tar.gz
$ tar zxvf /tmp/teleport-ent-v3.0.1-linux-amd64-bin.tar.gz
$ sudo cp teleport-ent/teleport /usr/local/bin/
$ sudo cp teleport-ent/tctl /usr/local/bin/
```

2-2で取得したlicense.pemを配置する
- 当該ファイルは、scp等を用いてインスタンスの`/tmp/`にアップロードしていることとする

```
$ sudo mkdir /var/lib/teleport/
$ sudo cp /tmp/license.pem /var/lib/teleport/
```

3-0で用意したSSL証明書を配置する
- 当該ファイルは、scp等を用いてインスタンスの`/tmp/`にアップロードしていることとする
- 拡張子は`.pem`にすること

```
$ sudo cp /tmp/cert.pem /var/lib/teleport/
$ sudo cp /tmp/private.pem /var/lib/teleport/
```

pid配置場所を作成
```
$ sudo mkdir /var/run/teleport
$ sudo echo "d /var/run/teleport 0755 root root" > /etc/tmpfiles.d/teleport.conf
```

## 3-6. teleport.yamlの作成
```
$ sudo vi /etc/teleport.yaml
```
```
teleport:
  nodename: ip-10-0-155-112.ap-northeast-1.compute.internal　　### インスタンスの値
  advertise_ip: 10.0.155.112　　　         ### インスタンスの値
  log:
    output: stderr
    severity: DEBUG

  data_dir: /var/lib/teleport
  storage:
    type: dynamodb
    region: ap-northeast-1                ### 任意の値に設定
    table_name: cn-teleport               ### 任意の値に設定
    audit_table_name: cn-teleport-events　### 任意の値に設定
    audit_sessions_uri: s3://cn-teleport.cloudnative.co.jp/records　　### 任意の値に設定

auth_service:
  enabled: yes
  listen_addr: 0.0.0.0:3025
  license_file: /var/lib/teleport/license.pem

  authentication:
    type: local
    second_factor: otp
    u2f:
      app_id: https://localhost:3080
      facets:
      - https://localhost:3080

  cluster_name: cloudnative　　　　　　　   ### 任意の値に設定

  tokens:
  - "proxy,node:sudachi-kawaii"　　　　　　 ### 任意の値に設定

ssh_service:
  enabled: no

proxy_service:
  enabled: yes
  listen_addr: 0.0.0.0:3023
  tunnel_listen_addr: 0.0.0.0:3080
  web_listen_addr: 0.0.0.0:3080
  public_addr: cn-teleport.cloudnative.co.jp:443  ### 3.0で用意したAレコードに設定
  https_cert_file: /var/lib/teleport/cert.pem
  https_key_file: /var/lib/teleport/private.pem
```

## 3-7. teleport.serviceの登録
```
$ sudo vi /etc/systemd/system/teleport.service
```
```
[Unit]
Description=Teleport SSH Service
After=network.target

[Service]
Type=simple
Restart=on-failure
ExecStart=/usr/local/bin/teleport start --config=/etc/teleport.yaml --diag-addr=127.0.0.1:3434 --pid-file=/var/run/teleport/teleport.pid -d
ExecReload=/bin/kill -HUP $MAINPID
PIDFile=/var/run/teleport.pid

[Install]
WantedBy=multi-user.target
```

systemctlへ登録
```
$ sudo systemctl daemon-reload
$ sudo systemctl enable teleport
$ sudo systemctl start teleport
```
## 3.8. 管理者ユーザーを登録
```
$ sudo tctl users add --roles admin admin
``` 
表示されたURLにアクセスして、初期パスワードと二要素認証を設定すること

# 4. Nodeの追加
## 4-1. インスタンス要件
３で構成したAuth/Proxyに疎通可能なサブネットにLinuxインスタンスを起動する。

また、本手順においては、Nodeサーバを配置するサブネットは、インターネット疎通可能な経路を確保されているものとする。

## ４−２. インスタンスプロファイルの作成とアタッチ
インスタンスプロファイルを作成し、3-2で作成したIAMポリシーのうち、`teleport-node-`のプレフィックスがついているIAMポリシーをアタッチする。

4-1で作成したインスタンスにアタッチする。

## 4-3. セキュリティグループの設定
各ポートの用途は[こちら](https://gravitational.com/teleport/docs/admin-guide/#ports)を参照すること
### Inbound
| ポート | Source |
----|---- 
| ３０２2 | Proxyサーバ |

### Outbound
制限なし

## 4-4. 証明書の発行
３で構成したAuthサーバで以下コマンドを実行して、証明書を発行する。
```
$ sudo tctl auth export --type=tls > ca.cert
```

## 4-5. モジュールを配置する
Nodeサーバで2-1でダウンロードしたモジュールをインスタンスに配置する
```
$ cd /tmp/
$ curl -O https://get.gravitational.com/teleport/3.0.1/teleport-ent-v3.0.1-linux-amd64-bin.tar.gz
$ tar zxvf /tmp/teleport-ent-v3.0.1-linux-amd64-bin.tar.gz
$ sudo cp teleport-ent/teleport /usr/local/bin/
```

4-4で発行した証明書を配置
* scpで/tmpに配置しているものとする
```
$ sudo mkdir -p /var/lib/teleport
$ sudo cp /tmp/ca.cert /var/lib/teleport/ca.cert
```

auth_tokenの配置
* 3-6で設定したteleport.yamlのauth_tokenの値を設定すること
```
$ sudo echo "sudachi-kawaii" > /var/lib/teleport/token
```

## 4-6. teleport.yamlの作成
```
$ sudo vi /etc/teleport.yaml
```
```
teleport:
  auth_token: /var/lib/teleport/token
  nodename: HOSTNAME             ### Nodeサーバのホスト名に置き換え
  advertise_ip: xxx.xxx.xxx.xxx  ### Auth/Proxyサーバから到達可能なIPアドレスを設定
  log:
    output: stderr
    severity: DEBUG

  data_dir: /var/lib/teleport
  auth_servers:
    - xxx.xxx.xxx.xxx:3025       ### Auth/ProxyサーバのIPアドレスを設定

auth_service:
  enabled: no

ssh_service:
  enabled: yes
  listen_addr: 0.0.0.0:3022

proxy_service:
  enabled: no
```

## 4-7. teleport.serviceの登録
```
$ sudo vi /etc/systemd/system/teleport.service
```
```
[Unit]
Description=Teleport SSH Service
After=network.target

[Service]
User=root
Group=adm
Type=simple
Restart=always
RestartSec=5
ExecStart=/usr/local/bin/teleport start --config=/etc/teleport.yaml --diag-addr=127.0.0.1:3434 --pid-file=/var/run/teleport.pid
ExecReload=/bin/kill -HUP $MAINPID
PIDFile=/var/run/teleport.pid
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

systemctlへ登録
```
$ sudo systemctl daemon-reload
$ sudo systemctl enable teleport
$ sudo systemctl start teleport
```
