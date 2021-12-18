# 吉里吉里SDL2のiOS版をビルドする

**MacOS上でのビルド**が前提となります。

## 準備

### Xcodeのインストール

iOS開発をするために必須のツールです。もうインストールしている人は飛ばしてください。

Xcodeは以下のリンクからダウンロードできます。

[https://developer.apple.com/jp/xcode/](https://developer.apple.com/jp/xcode/)

Xcodeをインストールしたら、一度開いて「Additional Tools for Xcode 」もインストールしておきます。

### homebrewのインストール

PythonやSDL2をインストールするために必要です。もうインストールしている人は飛ばしてください。

Homebrewは以下からインストールできます。

[https://brew.sh/index_ja](https://brew.sh/index_ja)

### 各種ツールのインストール

Homebrewでビルドに必要な各種ツールをインストールしていきます。なお、以下よりターミナル作業となります。

```sh
#git
brew install git
#python3(pip3の導入のため)
brew install python3
#SDL2
brew install sdl2 sdl2_image sdl2_ttf sdl2_mixer sdl2_gfx sdl2_net
#pip3でmesonをインストール
pip3 install meson
```
## 吉里吉里SDL2のビルド

GitHubからソースをクローンします。

```sh
git clone https://github.com/uyjulian/krkrsdl2.git
cd krkrsdl2/
git submodule update --init --recursive
```
mesonツールチェーンでbuild-iosフォルダを作成します。

(二回目以降のビルドでbuild-iosフォルダが残っている場合は--wipeオプションを付けるか、build-iosフォルダを削除してから行います)

```sh
meson build-ios
```

cmakeによりxcodeプロジェクトを作成します。

```sh
cd build-ios
cmake .. -GXcode -DCMAKE_SYSTEM_NAME=iOS -DSDL_SHARED=OFF
```

「krkrsdl2.xcodeproj」が出来上がるので、これをダブルクリックしてXcodeで開きます。
