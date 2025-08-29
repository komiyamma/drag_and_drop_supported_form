# DDSupportForm

「Chrome」や「New Edge」などのWebブラウザから「.NET Framework の Form」へと画像をドラッグ＆ドロップした際に、その画像をローカルにファイルとして保存するためのサンプルアプリケーションです。

## ■主な機能

- Webブラウザから画像データを直接ドラッグ＆ドロップで受け取ります。
- 受け取った画像をローカルの実行ファイルと同じディレクトリに保存します。
- `ImageProcessor`ライブラリを使用しており、WebPなどのモダンな画像形式にも対応しています。

## ■動作環境

- .NET Framework 4.8

## ■ビルドと実行方法

1.  `DDSupportedForm.sln` を Visual Studio で開きます。
2.  ソリューションをビルドします。（ビルド時に、必要なNuGetパッケージが自動的に復元されます）
3.  Visual Studioから実行（F5キー）するか、`bin/Debug` または `bin/Release` フォルダに生成された `DDSupportedForm.exe` を直接実行します。

## ■依存ライブラリ

このプロジェクトは、以下のオープンソースライブラリを使用しています。

- [ImageProcessor](https://github.com/JimBobSquarePants/ImageProcessor)
- [ImageProcessor.Plugins.WebP](https://github.com/JimBobSquarePants/ImageProcessor)
