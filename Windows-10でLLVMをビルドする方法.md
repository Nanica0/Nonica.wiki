# Windows 10でLLVMをビルドする方法

NonicaはバッグエンドにLLVMを利用する予定のため、Windows 10でビルドする方法を記載する。

## LLVMのVersionについて

LLVMのバージョンは8.0.xを使用する。
> Nonicaは2019年12月時点でRustにて開発中であり、LLVM用のラッパーにinkwellを使用するので、
> 2019年12月時点でinkwellが対応しているLLVMの最新版が8.0.xなので、それを使用することにした。

## 環境

ビルドに必要となるアプリ

1. Visual Studio 2017(VC++含む)

    > LLVM 8.0.1のビルドにはVisual Studio 2017のみサポートされている。  
    > (LLVM公式コミュニティによってビルド可能なことが確認されている)  
    > Visual Studio 2019などの別のバージョンでは動作確認されていないため注意。  
    > 私の環境ではVisual Studio 2017 Communityを使用した。

2. [CMake](https://cmake.org)

    > LLVM 8.0.1のビルドにはCMake Version 3.4.3以上が必要とされている。  
    > ([LLVM公式ドキュメント](http://releases.llvm.org/8.0.1/docs/CMake.html#quick-start)に必要要件が記載されている)  
    >  私の環境では2019年12月時点での最新版であるVersion 3.16.1を使用した。

    CMakeのexeファイルの場所にPATHを通しておく必要がある。

    > 方法は問わない。  
    > インストール時にPATHを通すか聞かれるので、その時に設定する。  
    > もしくは、環境変数に`C:\Program Files\CMake\bin`を追記する。  
    > (`C:\Program Files\CMake\bin`はCMakeのデフォルトのインストール先なので状況に応じて適時読み替えること)

## LLVMのビルド手順

1. GitHubの[LLVM-Projectページ](https://github.com/llvm/llvm-project)からLLVMのソースコードをダウンロードする。

    > 方法は問わない。  
    > 私はGitHub Desktopアプリケーションを使用して
    > [File] > [Clone repository...]からダウンロードした。

2. ダウンロードしたリポジトリ上で`llvmorg-8.0.1`のタグを指定してチェックアウトする。

    ```console
    $ git checkout refs/tags/llvmorg-8.0.1
    ```

3. Visual Studio 2017を起動する。

4. [ファイル] > [開く] > [フォルダー]から、llvmのCMakeLists.txtがあるディレクトリを開く。

    > GitHub Desktopでダウンロードした場合は`~\Documents\GitHub\llvm-project\llvm`になる。

5. [プロジェクトの設定]コンボボックスを[x64-Release]を選択。

    > プロジェクトの設定を変更する度にCMakeが走るのでしばらく待つ必要あり。

6. [CMake] > [インストール] > [LLVM] を選択してビルド&インストールを開始する。

    > LLVMはソースコードが膨大なのでビルドには数時間を要する。

7. インストール先にPATHを通す。

    インストール先は`~\CMakeBuilds\[ランダムな文字列]`の下にある。  
    PATHは`~\CMakeBuilds\[ランダムな文字列]\install\x64-Release\bin`に通す。

上記の手順が全て完了すれば、LLVM 8.0.1を使用する準備が整う。

#### 参考サイト

* [LLVMに実行可能コードの生成をまかせたい - Qiita](https://qiita.com/k2ymg/items/653c5b22b74a091be604)
* [Overview — LLVM 8 documentation](http://releases.llvm.org/8.0.1/docs/index.html)