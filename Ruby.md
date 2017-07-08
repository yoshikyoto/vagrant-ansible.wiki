Ansibleでrubyをinstallするのが（主にrbenvが）面倒なので手動で入れる

rbenvとruby-buildを入れる（ruby-buildを入れないとrbenv installできない）

.bash_profileに以下を追記

```
export PATH=$HOME/.rbenv/bin:$PATH
eval "$(rbenv init -)"
```

他に実行したコマンド

```
gem install rails
gem install bundler
```

なんかbuldle installのsqliteで止まってしまうのでsqliteをインストール

```
yum install sqlite
```