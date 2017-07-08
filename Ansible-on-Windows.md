# WindowsでVMにAnsibleを流す方法

二択だと思っている

1. WindowsになんとかしてAnsibleらしきものをインストール
2. vagrant上からlocalhostに対してAnsibleを流す

1はめんどそうなので2で解決する。

# 参考

[[Ansible] sshで繋がずにlocalhostで実行する](http://qiita.com/hnakamur/items/c7c4f7277c07a14a4a59)

# 手順

```
> vagrant ssh

$ sudo yum -y upgrade
$ sudo yum install ansible
$ ansible-playbook ansible/provision.yml --connection=local
```

# Memo

* 何故かAnsibleでyum -y upgradeすると死ぬのでyum系はスキップ