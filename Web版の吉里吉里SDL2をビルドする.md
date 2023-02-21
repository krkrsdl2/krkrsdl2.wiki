**Ubuntu/MacOSでのビルド**を解説します。他の環境の場合は必要に応じて読み替えてください。

ChromeOSのLinux環境やDebian GNU/Linuxでのビルド方法はUbuntuと同じです。

なお、Web版のビルド済みバイナリは[ダウンロード](https://github.com/krkrsdl2/krkrsdl2#%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)ページにあります。

## 準備

### homebrewのインストール(MacOSのみ)

gitやPython3をインストールするために必要です。

Homebrewは以下からインストールできます。

[https://brew.sh/index_ja](https://brew.sh/index_ja)

### 各種ツールのインストール

Homebrewでビルドに必要な各種ツールをインストールしていきます。なお、以下よりターミナル作業となります。

MacOS
```sh
#git
brew install git
#python3(pip3の導入のため)
brew install python3
```

Ubuntu
```sh
#git
sudo apt install git
#python3(pip3の導入のため)
sudo apt install python3
sudo apt install python3-pip
```

共通
```sh
#pip3でmesonをインストール
pip3 install meson
```
### Emscriptenのインストール

homebrewでインストールしたemscriptenではビルドできません。

githubから3.1.24を取ってきてください。

```sh
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
emsdk install 3.1.24 #もしくは./emsdk install 3.1.24
emsdk activate 3.1.24
source emsdk_env.sh
```

その後、画面の指示に従ってログインプロファイルに登録してください。

例として

```sh
- Configure emsdk in your shell startup scripts by running:
    echo 'source "/Users/puri/emsdk/emsdk_env.sh"' >> $HOME/.zprofile
```

など出てくるので、これをコピペしてそのまま実行してください。

## ソースのクローン
Githubからソースをクローンします。

```sh
git clone https://github.com/uyjulian/krkrsdl2.git
cd krkrsdl2/
git submodule update --init --recursive
```
## ビルド

mesonツールチェーンを使用し、build-jsフォルダにビルドします。

```sh
curl -OL https://gist.githubusercontent.com/uyjulian/7e5c2007c2f49349b298baf25dec3361/raw/bc9cf303bd48019f3d93f80b63905ee2a060b0f6/emscripten_meson.ini
meson build-js --cross-file emscripten_meson.ini
cd build-js
ninja
```
## 確認
build-jsフォルダに以下のファイルができていることを確認します。

- index.html
- krkrsdl2.js
- krkrsdl2.wasm

同じフォルダに吉里吉里のリリーサーでdata.xp3を作成して配置すると、読み込まれて実行されます。

ローカルでの実行はローカルサーバーを使ってください。

例えば

```sh
python3 -m http.server 8000
```
として「localhost:8000」をブラウザで開いてください。


