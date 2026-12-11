<div align="center">
  <img src="./docs/public/NASDK-Dark.png" alt="NASDK" width="160">
  <h1>NASDK</h1>
  <p>面向长时任务的多应用通信与有限资源工作流运行时</p>
  <span>
  <a href="https://github.com/ChenYFan/NASDK/actions/workflows/test.yml">
    <img src="https://github.com/ChenYFan/NASDK/actions/workflows/test.yml/badge.svg" alt="Test" />
  </a>
  |
  <a href="https://nasdk.eurekac.cn">
    <img src="https://img.shields.io/badge/document-%E5%AE%98%E6%96%B9%E6%96%87%E6%A1%A3-brightgreen" alt="Document" />
  </a>
  </span>

</div>

Nyirusu Application Software Development Kit 是一款全双工通信协议与有限资源流式运行时，专门为长程流水线任务和远程任务执行设计。

## 安装

需要 Node.js 20+。

```bash
npm install @nyirusu/nasdk
```

## 文档

[NASDK 中文文档](https://nasdk.eurekac.cn)

- [开始使用](./docs/guide/getting-started.md)
- [NApp 与请求句柄](./docs/guide/napp.md)
- [Event、Ability 与 Signal](./docs/guide/event-ability.md)
- [完整文档站](./docs/index.md)
- [设计意图](./docs/design/overview.md)

## 发布

`.github/workflows/release.yml` 发布主包 `@nyirusu/nasdk`。仓库的 `package.json` 和锁文件保留 `X.Y.Z` 基础版本：

| 分支 | 触发方式 | npm | GitHub Release |
| --- | --- | --- | --- |
| `qa` | Actions → **Publish NASDK** → **Run workflow**，选择 `qa` | `X.Y.Z-qa-1`、`X.Y.Z-qa-2` …，dist-tag `qa` | 同版本的 `v` 标签，标记为 Pre-release |
| `main` | push 后自动校验并发布未发布的基础版本 | `X.Y.Z`，dist-tag `latest` | 同版本的正式 Release |

QA 序号按基础版本独立递增，同时检查 npm 上已有版本和 Git 标签。QA 安装命令：`npm install @nyirusu/nasdk@qa`。正式发布前，请更新 `package.json` 和 `package-lock.json` 的基础版本。

首次启用时，在 npm 的 `@nyirusu/nasdk` 包设置中添加 [Trusted Publisher](https://docs.npmjs.com/trusted-publishers)：选择 GitHub Actions，填写 `ChenYFan/NASDK` 和工作流文件名 `release.yml`。工作流通过 OIDC 获取发布权限，无需配置长期 npm token。GitHub Release 使用工作流的 `GITHUB_TOKEN`。

## License

MIT License
