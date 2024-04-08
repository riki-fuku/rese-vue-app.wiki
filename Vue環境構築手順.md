## nvm のインストール

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
source ~/.bashrc
```

以下の状態になっていればいい

```
nvm --version
0.38.0
```
## Node.js と npm のインストール

```
nvm install 'lts/'
```

以下の状態になっていればいい

```
node -v
v21.7.1
```