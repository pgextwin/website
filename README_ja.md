> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` の公式カタログサイトは `pgextwin/catalog` へ移行済みです。本リポジトリの GitHub Pages（`https://pgextwin.github.io/website/`）は、旧 URL からの静的リダイレクト専用として読み取り専用で維持されています。
>
> - **現行カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **現行カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央ビルド・配布リポジトリ**: https://github.com/pgextwin/build
> - **カタログ・CLI リポジトリ**: https://github.com/pgextwin/catalog
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues

# pgextwin 拡張機能カタログ Webサイト

[English](README.md) | 日本語

[pgextwinの日本語サイト](https://pgextwin.github.io/catalog/ja/)では、PostgreSQL拡張機能の**非公式Windows x64バイナリ**を探せます。

## ダウンロードまでの手順

1. 拡張機能名や説明で検索するか、PostgreSQLのメジャーバージョンで絞り込みます。
2. 公開状況、実行時の要件、上流ドキュメントを確認します。
3. 利用中のPostgreSQLメジャーバージョンに一致するZIPをダウンロードします。変更内容や付属ファイルの詳細は、リンク先のGitHub Releaseで確認できます。
4. ZIPのSHA-256を表示された値と照合してから、各拡張機能のインストール手順に従ってください。追加設定や再起動が必要な拡張機能もあります。

まとめてダウンロードする場合は、Windows CLI（v0.7.0）も利用できます。詳しくは[CLIのリリース一覧](https://github.com/pgextwin/catalog/releases)をご覧ください。

現在はPostgreSQL 15-19向けに公開しています。PostgreSQLのサポート終了後も、過去のバイナリをダウンロードできる場合があります。ダウンロードできても、PostgreSQLのサポートが継続しているとは限りません。

## pgextwin以外の入手先

サイトには、ほかのWindows向け配布元や将来の候補も掲載しています。これらは、カタログでpgextwinの公開パッケージと明記されている場合を除き、pgextwinのバイナリではありません。外部の配布物を利用する際は、各提供元のライセンス、互換性、サポート条件を確認してください。

## 言語と問い合わせ先

[日本語サイト](https://pgextwin.github.io/catalog/ja/) · [English website](https://pgextwin.github.io/catalog/en/)

pgextwinは独立したコミュニティプロジェクトです。拡張機能の使い方は上流ドキュメントを参照してください。問題がある場合は[Issueで報告](https://github.com/pgextwin/build/issues)してください。
