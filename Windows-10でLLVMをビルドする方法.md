# Windows 10でLLVMをビルドする方法

NonicaはバッグエンドにLLVMを利用する予定のため、Windows 10でビルドする方法を記載する。

## LLVMのVersionについて

LLVMのバージョンは8.0.xを使用する。
> Nonicaは2019年12月時点でRustにて開発中であり、LLVM用のラッパーにinkwellを使用するので、
> 2019年12月時点でinkwellが対応しているLLVMの最新版が8.0.xなので、それを使用することにした。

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

    > LLVM 8.0.1のビルドにはVisual Studio 2017のみサポートされている。  
    > (LLVM公式コミュニティによってビルド可能なことが確認されている)  
    > Visual Studio 2019などの別のバージョンでは動作確認されていないため注意。  
    > 私の環境ではVisual Studio 2017 Communityを使用した。

> todo: 後で続きを書く