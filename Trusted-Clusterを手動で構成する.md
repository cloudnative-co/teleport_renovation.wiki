# はじめに
FirewallやVPCでネットワークが分割されている場合、各サイトでTeleport Cluster(Auth,Proxy,Nodeの集合体)を構成し、それぞれをTrusted Clusterとして連結することで統合して利用することができる。

本稿では、既存のTeleport Cluster同士をTrusted Clusterで連結する手順を記載する。

本手順を実施することで、以下のような構成になる。
* 手順の内容はピンクの箇所のみ記載する

![Teleport-Trusted-Cluster.png](https://github.com/cloudnative-co/teleport_renovation/blob/master/Picture/Teleport-Trusted-Cluster.png)

Trusted Clusterを理解する上での留意点を以下に示す。

* Trusted Clusterは相互接続ではなく、一方向接続である。
* どちらかのTrusted Clusterを主とし、もう片方のTrusted Clusterを従として連結する。
* 主のTeleport Clusterから、従のTeleport Cluster配下のNodeへ接続することができる。
* 従のTeleport Clusterから、主のTeleport Cluster配下のNodeへ`接続することはできない。`

# 工程
1. ネットワーク設定
1. Trusted Cluster Tokenを設定
1. Teleport ClusterをTrusted Clusterとして連結

# 前提
本手順を行う前に、以下前提を満たしていること

* ２つのTeleport Cluster(Auth,Proxy,Nodeの集合体)が構成済みであること
* それぞれのTeleport ClusterのProxy間でネットワークの接続性が確保できること

# 1. ネットワーク設定
主となるTeleport ClusterのProxyのSecuritｙ Groupに以下エントリを追加すること。
### Inbound
| ポート | Source |
----|---- 
| ３０８０ | 従となるTeleport ClusterのProxyサーバのIP |

### Outbound
制限なし

# 2. Trusted Cluster Tokenを設定
主となるTeleport ClusterのAuthのteleport.yamlを編集し、auth_serviceセクションのtokensにtrusted_clusterのTokenを追記する。
```
$ sudo vi /etc/teleport.yaml
```
```
前略
auth_service:
  enabled: yes
中略
  tokens:
  - "trusted_cluster:sudachi-kawaii"    ### 任意の値を設定
後略
```

サービス再起動
```
$ sudo systemctl restart teleport
```
# 3. Teleport ClusterをTrusted Clusterとして連結
従となるTeleport ClusterのAuthサーバにて、以下作業を実施

cluster.yamlを作成
```
$ sudo vi /tmp/cluster.yaml
```
```
kind: trusted_cluster
version: v2
metadata:
  name: teleport
spec:
  enabled: true
  token: sudachi-kawaii                           ### 2.で設定した値を設定
  tunnel_addr: xxx.xxx.xxx.xxx:３０８０               ### 主となるTeleport ClusterのProxyのIPアドレスを設定。ポートはteleport.yamlの設定に準じること。
  web_proxy_addr: xxx.xxx.xxx.xxx:３０８０            ### 主となるTeleport ClusterのProxyのIPアドレスを設定
  role_map:
    - remote: "admin"
      local: ["admin"]
```

Teleport Clusterとして連結
```
$ sudo tctl create /tmp/cluster.yaml
```