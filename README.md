![Zelta Logo](https://zelta.space/index/zelta-banner.svg)
# Zelta has moved

**All versions of Zelta are now in [bell-tower/zelta](https://github.com/bell-tower/zelta).** This repository held the Go rewrite while it was in development. It is no longer updated, and its full history is included in the main repository.

| Looking for | Go to |
|---|---|
| Zelta 1.3 Beta (Go) | [bell-tower/zelta](https://github.com/bell-tower/zelta) |
| Zelta 1.2, the stable release (Awk) | [`release/1.2.0`](https://github.com/bell-tower/zelta/tree/release/1.2.0) |
| Documentation | [zelta.space/docs](https://zelta.space/docs/) |
| Bug reports and questions | [Issues](https://github.com/bell-tower/zelta/issues) |

## If you have a clone of this repository

Point it at the main repository. Your `main` branch fast-forwards:

```sh
git remote set-url origin https://github.com/bell-tower/zelta.git
git pull --ff-only origin main
```

## If you use the Go module

The import path is still `zelta.space`. Until Zelta 1.3.0 is released, `go install zelta.space/cmd/...@latest` fetches the last version from this repository. For the current beta, build from the [main repository](https://github.com/bell-tower/zelta).
