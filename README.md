# hyc.ac 发布入口

本站的完整产品源码、Issues、PR 和上游升级历史位于 [Hi-Yincan/LifeOS](https://github.com/Hi-Yincan/LifeOS)。此仓库仅保存 GitHub Pages 发布配置，保持 hyc.ac 根域名及 blog/gallery 项目站入口。

## 仓库内容

- `deployment.json`：来源仓库及固定的完整提交 SHA。
- `.github/workflows/deploy.yml` 负责核验站点、按需重建和手动发布。
- 本说明：职责与回退方法。

源码、依赖和构建产物不提交到此仓库。工作流使用内置的 contents:read 和 actions:read 权限读取公开 LifeOS 及其产物，无需额外长期 token。

## 发布

1. 在 LifeOS 完成功能、合并和产品 CI。
2. 将此仓库 `deployment.json` 的 commit 更新为已验证的 LifeOS **40 位完整 SHA**，评审后提交 main。
3. 在 main 手动运行 **Publish LifeOS**。默认 `deploy=false` 只验证，`deploy=true` 才部署。普通 push 不自动上线。`expected_commit` 和 `expected_config` 可分别限定源码与发布配置的 SHA。
4. 工作流只复用 LifeOS main 上该 SHA 对应的成功 Product checks 产物 `site-<SHA>-<运行尝试编号>`，按 ID 下载并校验 SHA-256、版本、域名、索引和公开内容。检查失败或校验不符立即停止。归档缺失、过期或指定 `rebuild=true` 时按固定 SHA 执行 `yarn build`、lint、单元、服务和完整浏览器测试。仅把 `source/out` 上传到 Pages，保留 `.index`。
5. 检查 https://hyc.ac/release.json 的源码及发布配置 SHA，验证首页、作品集、商店、设置、https://hyc.ac/blog/ 和 https://hyc.ac/gallery/。

新版站点声明 `content: "projects-only"`。工作流只接受作品快照，拒绝旧个人资料和旧头像文件。公开版本记录保留源码 SHA、配置 SHA、运行编号及归档校验信息，仓库名称仅在工作流内核对。回退到无内容标记的历史版本时仍会按旧格式检查个人资料，上线前需核对该版本的公开范围。

Pages 使用 GitHub Actions 模式，自定义域名在本仓库 Pages 设置中为 `hyc.ac`。域名现有 DNS 保持不变；LifeOS 源码仓库不再直接托管生产 Pages。部署 job 使用 pages:write + OIDC；构建 job 不获得 Pages 写权限。

也可以在 LifeOS 仓库执行 `node scripts/product/publish-pages.mjs <完整源码SHA>`。默认仅验证已固定的版本。显式指定 `--pin` 会创建并合并只更新版本文件的 PR，指定 `--deploy` 才上线。命令等待检查结束并在部署后核对线上版本，详见 [发布手册](https://github.com/Hi-Yincan/LifeOS/blob/main/specs/deployment/pages.md)。

## 回退

将 deployment.json 恢复到已验证的 LifeOS SHA，提交 main 后手动发布。统一构建前的历史提交按当时的命令重建和验收，校验通过后将发布记录统一为 `mode: "static"`。首次 OS 版本为 `86620989ec6446ab55aba0a16c237a200254bfb1`。源码仓库的站点归档保留 7 天，Pages 产物保留 30 天。部署日志与线上 release.json 用于追踪版本。不要强推 main 或改 DNS 来回退代码。

旧首页 pages-live 分支保留于 LifeOS，此发布仓库没有该分支。LifeOS 只有一套静态站点，所有人读取相同内容。独立信息源管理与真实看板数据接入继续单独规划。完整范围和限制见 [LifeOS 发布手册](https://github.com/Hi-Yincan/LifeOS/blob/main/specs/deployment/pages.md)。

## 历史链接

原 Hi-Yincan.github.io 仓库已改名为 LifeOS。旧的 Issue、PR、源码链接请把仓库名改为 LifeOS；本仓库不承接原 Issue 编号，外部旧收藏不会自动重定向。
