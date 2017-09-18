## 全体構成
![](https://raw.githubusercontent.com/userlocalhost/iw2017-st2/master/docs/images/hanson_ar_01.png)

## シナリオ概要
(mock) SensuClient から送られる障害通知を StackStorm で検知し、vSRX に対する復旧処理を行うルールを記述し、動作を確認する。

## 各種仕様

### イベント通知

Sensu Client (Mock) は以下の Check Result を送り、これらを Sensu Pack を通じて StackStorm に通知する

| 送信元 | 通知名 | 通知内容 |
|:-------|:-------|:---------|
| srv001 | info_load_average | サーバのロードアベレージが 20 を超えたことを通知 |
| srv001 | info_process_http_normality | http プロセスが停止したことを通知 |
| vsrx-1 | info_hw_port_normality | ポート `ge-0/0/0.0` がリンクダウンしたことを通知 |

### 復旧処理
以下のエラーに対して、次のアクションを実施する

#### 検知するエラー
(TODO)

#### 実際の処理
(TODO)

#### Rule の記述
```
(TODO)
```

### 動作確認方法
(TODO)