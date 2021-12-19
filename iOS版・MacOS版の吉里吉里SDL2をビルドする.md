**MacOS上でのビルド**が前提となります。

なお、MacOS版のビルド済みバイナリは[ダウンロード](https://github.com/krkrsdl2/krkrsdl2#%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)ページにあります。

## 準備

### Xcodeのインストール

iOS/MacOS開発をするために必須のツールです。もうインストールしている人は飛ばしてください。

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

## ソースのクローン
GitHubからソースをクローンします。

```sh
git clone https://github.com/uyjulian/krkrsdl2.git
cd krkrsdl2/
git submodule update --init --recursive
```

クローン後「iOSビルドの作成」「MacOSビルドの作成」へと進みます。

## iOSビルドの作成
### XCodeプロジェクトの作成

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

build-iosフォルダに「krkrsdl2.xcodeproj」が出来上がるので、これをダブルクリックしてXcodeで開きます。

### XCode上の操作

以下、必要な修正です。Xcode 13.1を前提とします。

なお、Apple Developer Program登録手続きやXcodeの使い方についてはここでは省略します。

* target → krkrsdl2 → General 
   * Display Name：これはアプリ名となります。
   * Bundle Identifer：Apple Store Connectにアップロードする場合は、一意のものとすること。
      * 所有するドメインを逆に並べた形（例:test.bar.foo）にするのが慣例です。
   * Version　例えば「0.0.1」など。
   * Build 例えば「1」など。Apple Store Connectにアップロードする場合は、インクリメントが必要です。
* target → krkrsdl2 → Signing & Capabilities
   * Apple Store Connectにアップロードする場合や実機でのテストが必要な場合は、「Automatically Manage Signing」にチェックを入れます。

* dataフォルダ
   * 吉里吉里のdataフォルダをここにコピーします。krkrsdl2/dataフォルダに同期しています。

* アイコン/スプラッシュスクリーン
   * krkrsdl2フォルダ　→　Resources → Images.xcassets　にあります。必要に応じて変更します。

「▶」ボタンを押すと実行されます。

### iOS版特有の特記事項について
#### 起動時のstartup directory/fileについて

アプリの開始時点で「<app name>.app/Contents/Resources/」の以下のディレクトリやファイルが検索されます。

- content-data
- data
- data.xp3
- data.exe

なお、「krkrsdl2/data」ディレクトリは自動的にコピーされます。

#### コマンドライン引数について

iOSには「コマンドライン引数」の概念が存在しません。

コマンドライン引数の指定が必要なら「src/core/base/sdl2/SysInitImpl.cpp」の「TVPBeforeSystemInit」をハードコーディングする必要があるでしょう。

## MacOSビルドの作成
### ninjaを利用する場合
mesonツールチェーンでbuild-macosフォルダを作成します。

(二回目以降のビルドでbuild-macosフォルダが残っている場合は--wipeオプションを付けるか、build-iosフォルダを削除してから行います)

```sh
meson build-macos
cd build-macos
```

ninjaを実行します。

```sh
ninja
```

build-macosフォルダ内に「krkrsdl2」バイナリが作成されます。

「./krkrsdl2」で実行できます。

```sh
build-macos % ./krkrsdl2
(info) Data path : file://./users/puri/library/application support/krkrsdl2/
Kirikiri SDL2 Executable core /0.0.0.0 (Compiled on Dec 18 2021 21:52:39) TJS2/2.4.28 Copyright (C) 1997-2013 W.Dee and contributors All rights reserved.
The details of version information can be perused if -about is attached and started. 
Program started on Mac OS X (Mac OS X)
(info) Rebuilding Auto Path Table ...
(info) Total 0 file(s) found, 0 file(s) activated. (0ms)
(info) Total physical memory : 17179869184
(info) Selected project directory : file://./users/puri/downloads/krkrsdl2/build-macos/
(info) Specified option(s) (earlier item has more priority) : (none)
(info) Loading startup script : startup.tjs
(info) Rebuilding Auto Path Table ...
(info) Total 0 file(s) found, 0 file(s) activated. (0ms)
Script exception raised
Cannot find storage startup.tjs

```

### Xcodeプロジェクトを作る場合

デバッグなどの目的でXCodeプロジェクトを作成する場合です。<br>
(※21/12/18 現在XCode上ではビルドが通りませんが、参考情報として記述します)

同様にbuild-macosフォルダを作成してから、cmakeでXcodeプロジェクトを作成します。

```sh
meson build-macos
cd build-macos
cmake .. -G Xcode -DSDL_SHARED=OFF
```

build-macosフォルダ内に「krkrsdl2.xcodeproj」が作成されるので、ダブルクリックしてXcodeで開きます。

## 困ったときは

### The Legacy Build System will be removed in a future release ~というエラーが出現した場合
 
> The Legacy Build System will be removed in a future release. You can configure the selected build system and this deprecation message in File > Project Settings.

上記のエラーが出現した場合は、「File → Project Settings→ Build System」を「New Build System」に変えて再度実行してみてください。

