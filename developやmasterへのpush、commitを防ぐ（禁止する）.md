### はじめに
ブランチ名をターミナルに表示させていてもなお、pushミスをしてしまうことがあります。<br>
リモートのdevelopへ直接pushしてしまうと開発へ影響が出るので避けたいです。

### 対策

対策として、developへのcommitとpushを防ぐ設定をしておくことができます。

利用する機能は`Git フック`です。Git フックは、特定のアクションが発生した時にカスタムスクリプトを実行する機能です。<br>
具体的には、commitやpushを行う際に実行することができます。<br>
この時実行するスクリプトで、commitやpushの対象ブランチがdevelopやmasterであれば、commitやpushをしないようにして防ぎます。

参考：[Git フック](https://git-scm.com/book/ja/v2/Git-%E3%81%AE%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA-Git-%E3%83%95%E3%83%83%E3%82%AF)

### 設定
手順は以下の3つです。

1. `プロジェクトルート/.git/hooks`下に`pre-commit`（`pre-push`）を作成
2. 作成した`pre-commit`（`pre-push`）に下のスクリプトを書き込み
3. `pre-commit`（`pre-push`）実行権限を与える

```
# 対象のディレクトリに移動する
$ cd ~/tmp_git_practice

# pre-pushファイルを作成する
$ cd .git/hooks
$ vim pre-push   # ここにスクリプトを書く

# 実行権限「x」をつける
$ chmod +x pre-push
```
### スクリプト
```shell
#!/bin/bash

# commitを禁止するブランチ
readonly MASTER='master'
readonly DEVELOP='develop'

branch="$(git symbolic-ref HEAD 2>/dev/null)" || \
       "$(git describe --contains --all HEAD)"


if [[ "${branch##refs/heads/}" = $MASTER ]]; then
    echo "can't commit on ${MASTER} branch."
    exit 1
fi
if [[ "${branch##refs/heads/}" = $DEVELOP ]]; then
    echo "can't commit on ${DEVELOP} branch."
    exit 1
fi
```

※上記はcommitに対するメッセージが出ます。pushの設定ではcommitをpushに置き換えてください。<br>
※もっといいスクリプトお待ちしております。

参考：
- [[Git] 特定のブランチに対するpushを禁止し、ミスをシステム的に防ぐ](https://qiita.com/sensuikan1973/items/e6ab84403338a874b3aa)
- [ローカルでmasterでのcommitを禁止する](https://qiita.com/hondy12345/items/19f5cc66cafb0feb92a8)
