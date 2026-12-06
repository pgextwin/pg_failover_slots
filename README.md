> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_failover_slots` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_failover_slots/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_failover_slots on Windows

This pgextwin pilot tests upstream pg_failover_slots v1.2.1 at commit
`27b1ef236ddd8488be6707196517fb4f9aa90140` on PostgreSQL 15–18 for Windows x64.
The PR workflow builds with MSVC against the standard PostgreSQL Windows
installation.

Upstream tag `v1.2.1` is a lightweight tag (it points directly at the commit;
there is no tag object and therefore no tag signature). The fixed commit
itself carries a GitHub web-flow signature reported as verified by the
GitHub API.

Unlike the SQL extensions in this fleet, pg_failover_slots is a
shared-preload library: there is no `.control` file, no SQL files, and no
`CREATE EXTENSION`. The module must be loaded via
`shared_preload_libraries=pg_failover_slots`; `_PG_init` registers the
`pg_failover_slots worker` background worker and installs the
`ClientAuthentication_hook`. The smoke test starts a disposable PostgreSQL
server with the library preloaded, confirms the worker starts, checks the
`pg_failover_slots.version` GUC, and looks for the worker start line in the
server log.

Note: the upstream in-code version macro still reports `1.2.0` while the
release is 1.2.1. The smoke test only requires the version GUC to be present
and non-empty.

The upstream PostgreSQL License is included in [LICENSE](LICENSE).
