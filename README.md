# アクセス情報
<details>

<details open><summary>IPアドレス(Conoha)<summary>

```
160.251.181.226 / ?SContract01rae
```


<details open><summary>サーバログインアカウント<summary>

```
rae / perorin01
```

# Conohaを使ったサーバ構築手順メモ

***セキュリティグループはdefault状態だと、ConohaGUI上コンソールからしかサーバ側の操作ができない。***
<br>
ssh接続コマンド(初めはrootユーザしかないためrootで記載):
```
ssh root@IPアドレス
```

1. ローカルからsshへの接続ができないためセキュリティグループ「IPv4v6-SSH」を追加する
2. コンソールからsshを有効化する
```
sudo systemctl enable --now ssh
```
3. sshのステータスを確認する(activeであることを確認する)
```
systemctl status ssh
sudo ufw status verbose　#各ポートのステータスを確認
```
<br>
→ これでポート22にアクセスできる状態になる<br>
サーバにアクセスできる状態へ

4. サーバ内初期設定を行う

```
adduser rae
usermod -aG sudo rae
```

5. Conoha用に鍵を作成(公開鍵をサーバ側にコピーしておく)

```
ssh-keygen -t ed25519 -f ~/.ssh/testServe -C "rae@conoha"
mkdir -p /home/rae/.ssh
cp ~/.ssh/testServe.pub /home/rae/.ssh/authorized_keys
chmod 700 /home/rae/.ssh
chmod 600 /home/rae/.ssh/authorized_keys
chown -R rae:rae /home/rae/.ssh
```

6. ユーザとしてssh接続する（パスワード不要で入れるようになる）

```
ssh -i ~/.ssh/testServe rae@<サーバIP>
```
# Webサーバインストール
