# Create: Schematic Compute — Wiki

> 面向模组开发者的公开 API 文档。本页是入口；完整参考见 **[公开 API / Public API](Public-API)**。
> Developer-facing documentation for this mod's public API. Start here; the full reference is
> **[公开 API / Public API](Public-API)**.

## 这个模组给开发者的东西 / What this mod offers developers

- **自定义节点**：第三方注册自己的节点类型（schema + 服务端求值行为），节点可带自绘体部带与
  编辑区步进/循环按钮。
  **Custom nodes**: third parties register their own node types (schema + server-side evaluation),
  with an optional custom-drawn body band and edit-area stepper/cycler buttons.
- **宿主套件**：第三方方块可以成为图宿主，玩家用本模组编辑器直接编它的图。
  **Host suite**: third-party blocks can become graph hosts, edited with this mod's editor.
- **节点直连**：节点求值回调在服务端主线程直接读写提供方自己的方块（同 tick 双向）。
  **Provider-direct exchange**: the evaluation callback reads/writes the provider's own blocks on
  the server main thread (same-tick, bidirectional).
- **客户端外观**：`api.client` 提供节点体部带画笔与侧栏「方块」设置页（客户端专用）。
  **Client appearance**: `api.client` offers node body-band painters and sidebar Block settings
  pages (client-only).

## 版本与状态 / Versioning and status

- API 版本单源：`api.ApiVersion.CURRENT`，与模组版本解耦。
  Single source: `api.ApiVersion.CURRENT`, decoupled from the mod version.
- **现阶段 0.1.0 = experimental**：签名与语义可变；公开发布前不累计升版。首次破坏性变更升
  1.0.0（首个稳定面冻结点）。
  **Currently 0.1.0 = experimental**: signatures and semantics may change; no pre-release bumps.
  The first breaking change bumps to 1.0.0 (the first stable face's freeze point).
- 附属按区间守门，例如 `[0.1.0, 0.2.0)`；不要用模组版本区间推断 API 兼容性。
  Addons gate by range, e.g. `[0.1.0, 0.2.0)`; never infer API compatibility from mod-version
  ranges.
- 客户端专用面在 `api.client`；专用服务器不得加载它，注册一律放在客户端初始化事件里。
  Client-only surface lives in `api.client`; a dedicated server must never load it — register from
  a client setup event.

## 示例仓 / Example repositories

| 仓库 / Repo | 内容 / Content |
|---|---|
| [csc-example-addon](https://github.com/y15173334444/csc-example-addon) | 公开 API 的参考附属：自定义节点、可恢复重节点、准入登记 / the reference addon: custom nodes, resumable heavy node, roster enrolment |
| [csc-electric-push](https://github.com/y15173334444/csc-electric-push) | 真实接入形态：自持图宿主 + Sable 子级推进器 + 侧栏「最大推力」设置页 / a live integration: self-hosted graph host, Sable sub-level thruster, sidebar max-thrust page |

## 链接 / Links

- 源码与问题 / Source and issues: <https://github.com/y15173334444/create-schematic-compute>
- 完整 API 参考 / Full reference: **[公开 API / Public API](Public-API)**
