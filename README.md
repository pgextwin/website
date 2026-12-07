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

# pgextwin extension catalog website

[日本語](README_ja.md) | English

The [pgextwin website](https://pgextwin.github.io/catalog/en/) helps you find **unofficial Windows x64 binaries** for PostgreSQL extensions.

## Find a package

1. Search by extension name or description, or filter by PostgreSQL major version.
2. Check the extension's availability, runtime requirements, and upstream documentation.
3. Download the ZIP for your PostgreSQL major version. Open the linked GitHub Release for its release notes and other files.
4. Check the ZIP against its listed SHA-256 checksum before installing. Read the extension's installation instructions; some require preload configuration and a restart.

To download many packages at once, you can also use the Windows CLI (v0.7.0). See the [CLI releases](https://github.com/pgextwin/catalog/releases).

Packages are currently published for PostgreSQL 15–19. A published binary can remain downloadable after the PostgreSQL major reaches end of community support. Availability does not mean the PostgreSQL version is still maintained.

## Other Windows extension sources

The site also lists possible alternatives and future candidates. These are **not** pgextwin binaries unless the catalog explicitly identifies a published pgextwin package. Check each external provider's license, compatibility and support policy.

## Languages and help

[English website](https://pgextwin.github.io/catalog/en/) · [日本語サイト](https://pgextwin.github.io/catalog/ja/)

pgextwin is an independent community project. For extension behavior, consult the upstream documentation. [Report problems](https://github.com/pgextwin/build/issues).
