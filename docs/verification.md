# 0.2.0 验证 / Verification

环境 / Environment: Node.js 22.22.1, Magpie 0.1.6444, Linux.

54 项离线测试通过：Responses、域名限制、额度、缓存、续期锁与账号校验、双账号独立每日记录、账号独立锁、旧版 uncertain 迁移、无 Key 创建/复用、分页、分组选择、并发登录、未知创建结果和重登录恢复、403/429、验证码、损坏记录。

54 offline tests pass: Responses/origin restrictions, usage/cache, renewal locks/identity, independent account ledgers/locks, legacy uncertain migration, key create/reuse, pagination/group choice, concurrent logins, unknown provisioning/reconciliation, 403/429, CAPTCHA and corrupt state.

检查真实 tarball，确保包含 index、icon、lib、README/LICENSE 和发布文档，不含旧发布目录、凭据或运行记录；在独立 HOME 下通过 Magpie CLI 安装并读取选项。

Check the actual tarball for entry/icon/lib/README/LICENSE/docs and exclusion of older releases, credentials and ledgers; install/read options through Magpie CLI under an isolated HOME.

旧版本已观察到真实账号额度和今天已签到读数，但不能证明签到由插件完成。0.2.0 新增的真实第二账号登录、创建 Key、自然过期续期及跨日后台签到尚未验收；桌面模型选择器未操作。

A prior version observed real allowance and already-claimed status, which does not establish the plugin performed that claim. New live second-account login, key creation, natural-expiry renewal and cross-day scheduling remain unverified; the desktop picker has not been exercised.

本文件记录发布前验证；实际发布状态见 GitHub Releases、npm 和社区登记。 / This is the pre-release verification record; consult GitHub Releases, npm and the community registry for publication status.

## 2026-12-14 发布后实测 / Post-publication live checks

使用 Magpie 网关的公开额度接口获取账号 pin，通过 X-Magpie-Account 固定到两个已有账号；未读取凭据文件。以下调用均经用户授权，使用全新短会话，Responses 流式协议、low 思考和 256 个输出 token 上限。

Account pins came from the public local Magpie quota endpoint and were sent as X-Magpie-Account for two existing accounts; no credential files were read. The user authorized these live calls. Each used a fresh short session, streamed Responses, low reasoning and a 256-token output limit.

| 模型 / Model | 两个账号的结果 / Result for both accounts |
| --- | --- |
| gpt-6.1-sol | HTTP 200，输出 OK / HTTP 200, output OK |
| gpt-6-astra | HTTP 200，输出 OK / HTTP 200, output OK |
| gpt-6.3-astra | HTTP 400，上游明确暂停服务 / HTTP 400, explicit upstream maintenance message |

这些结果确认现有两个账号的 Sol 和 Astra 调用可用；不能证明长会话、所有并发或之后的服务稳定，也不替代新账号登录、创建 Key、自然过期和跨日签到验收。维护中的 6.3 不应当作余额不足或插件登录故障。

These results verify Sol and Astra calls on both existing accounts. They do not establish long-context, concurrent or future reliability, nor acceptance of a new sign-in, key creation, natural expiry or next-day check-in. The 6.3 maintenance response is not a balance or plugin sign-in failure.

从 registry.npmjs.org 下载了公开发布的 0.2.0 tarball；SHA-512 与登记的 dist.integrity 一致，解包后成功载入插件和三个模型定义。这验证公开包可下载和加载，不代表已被 Magpie 市场收录。

The published 0.2.0 tarball was downloaded from registry.npmjs.org, its SHA-512 matched dist.integrity, and its plugin plus three model definitions loaded after extraction. This verifies public package availability and loading, not market listing.

市场登记 PR：https://github.com/magpie-community/plugins/pull/2505 。维护者 yetone 于 2026-12-14 17:19（北京时间）关闭，未合并，留言“感谢关注，日后会出相关合作方案，敬请期待。”此前工作流显示 action_required；关闭之后不能继续视为等待批准。公开 npm 包可手动安装，但尚未取得市场收录。

Market listing PR: https://github.com/magpie-community/plugins/pull/2505 . Maintainer yetone closed it without merging on 2026-12-14 at 17:19 China time, commenting that cooperation plans will come later. Earlier workflows reported action_required; the PR is no longer pending workflow approval. The public npm package remains manually installable, but market listing has not been granted.
