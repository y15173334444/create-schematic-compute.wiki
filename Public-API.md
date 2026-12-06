# 公开 API / Public API

> 适用 API 版本 / Applies to API version: **0.1.0（experimental）**。签名与语义在首次公开发布前可调整；
> 首个破坏性变更升 1.0.0。
> Signatures and semantics may change before the first public release; the first breaking change
> bumps to 1.0.0.

本文是机制级参考：包结构、类型族、生命周期、线程与预算纪律、以及客户端专用面的边界。
This is a mechanism-level reference: package layout, type families, lifecycle, threading and
budget discipline, and the boundaries of the client-only surface.

---

## 1. 包结构与不变式 / Package layout and invariants

- `io.github.y15173334444.create_schematic_compute.api`：**值级**公开面。签名只用 JDK / Minecraft
  公共类型与本包自有值类型，**不出现图域类型**（`GraphNode`/`NodeGraph`/`EvalSnapshot` 等）。
  The **value-level** public face. Signatures use JDK / Minecraft public types and own value types
  only — never graph-domain types.
- `...api.client`：**客户端专用**公开面（画笔、侧栏设置页）。引用了客户端类型，专用服务器不得
  加载；注册必须发生在客户端初始化事件（如 NeoForge `FMLClientSetupEvent`）。
  The **client-only** public face (painters, sidebar settings pages). It references client types, so
  a dedicated server must never load it; register from a client setup event.
- 信任模型：API 消费者 = 服务器上安装的模组 = 完全可信代码（与 mixin 作者同级），不做 OP 门控。
  Trust model: API consumers are installed mods — fully trusted code (the same level as mixin
  authors); no OP gating.
- 第三方代码不接触总线/私有信号的时序；需要跨方块的数据交换走「节点直连提供方方块」。
  Third-party code never touches bus/private-signal timing; cross-block exchange rides the
  provider-direct model instead.

---

## 2. 版本与兼容 / Versioning and compatibility

```java
ApiVersion api = ApiVersion.CURRENT;          // 单源 / single source
boolean ok = api.isAtLeast(0, 1, 0);          // 最低档位 / minimum tier
// 区间守门（推荐形态 / recommended range gate）:
boolean supported = api.compareTo(new ApiVersion(0, 1, 0)) >= 0
                 && api.compareTo(new ApiVersion(0, 2, 0)) < 0;
```

- x.y.z：x=破坏性、y=新功能（0.x 阶段 y 升级即破坏性）、z=修复。
  x.y.z: x = breaking, y = features (under 0.x a minor bump is breaking), z = fixes.
- **公开发布前不累计升版**：全部面同属 0.1.0 experimental；不要为每个功能升 y。
  **No pre-release bumps**: every face shares 0.1.0 experimental; do not bump y per feature.
- 模组版本区间（`mods.toml` 的 `versionRange`）只表达最低发行线，不推断 API 兼容性。
  The mod-version range (mods.toml `versionRange`) states the minimum release line only and never
  implies API compatibility.

---

## 3. 自定义节点 / Custom nodes

### 3.1 schema：`CustomNodeType`

```java
public record CustomNodeType(
    String id,                    // "modid:node_id"，小写、持久化稳定 / lowercase, persisted
    String title,                 // 编辑器标题 / editor title
    List<String> inputLabels,     // FLOAT 输入引脚 / FLOAT input pins
    List<String> outputLabels,
    List<CustomParam> params,     // 编辑器控件，不产引脚 / editor controls, no pins
    CustomNodeUi ui               // 体部带几何 + 编辑区按钮（null = 无）/ band + widgets
) { ... }
```

- `id` 随图 NBT 持久化（`type="custom"`、`cid=<id>`）；**改名等于断档**。
  `id` persists in graph NBT (`type="custom"`, `cid=<id>`); renaming breaks saves.
- 参数四类：`NUMBER` / `TEXT` / `BOOL` / `ITEM`；求值侧按 key 读取。
  Four param kinds: NUMBER / TEXT / BOOL / ITEM; the evaluation side reads them by key.
- 上限：参数控件 32 个；单个 TEXT 32768 字符；全部 TEXT 另有 32768 字符聚合帽。
  Caps: 32 controls; one TEXT 32768 chars; all TEXT share a 32768-char aggregate cap.
- 兼容构造：5 参与 4 参构造等价于 `ui = CustomNodeUi.NONE`。
  Compatibility constructors: the 5-arg and 4-arg forms mean `ui = CustomNodeUi.NONE`.

### 3.2 UI 声明：`CustomNodeUi`

```java
public record CustomNodeUi(NodeBodySpec body, List<CustomWidget> widgets) { ... }

public record NodeBodySpec(int extraWidth, int extraHeight) { ... }   // 0..320 / 0..400
public record CustomWidget(String paramKey, Kind kind, float step, int states) { ... }
// Kind: STEPPER（有限非零 step）/ CYCLER（states 2..64）
```

- **体部带**：节点引脚行之下、边框之内的绘制区域；`extraWidth` 加宽整节点，`extraHeight` 加高。
  几何进节点几何单源（渲染、裁剪、命中、连线根同源）。
  **Body band**: the area below the pin rows and inside the frame; extraWidth widens the node,
  extraHeight raises it. The geometry joins the node-geometry single source (rendering, culling,
  hit-testing and wire roots share it).
- **widget**：参数绑定的步进/循环按钮。`paramKey` 必须指向已声明的 `NUMBER` 参数；同键至多一个。
  写入走既有参数写 op（无新协议）。行序：字段行 → BOOL 行 → ITEM 行 → widget 行。
  **Widgets**: param-bound stepper/cycler buttons. paramKey must name a declared NUMBER param
  (one widget per key max). Writes ride the existing param-write op (no new protocol). Row order:
  fields → BOOL → ITEM → widgets.
- 编辑区内容超过视口上限（216 图空间像素）时节点高度收口，由滚动条浏览余下内容。
  When the edit content exceeds the viewport cap (216 graph-space px) the node height caps and a
  scrollbar browses the rest.

### 3.3 行为与上下文 / Behavior and context

```java
public interface CustomNodeBehavior {
    CustomNodeResult evaluate(CustomNodeContext ctx);
}

public interface CustomNodeContext {
    float[] inputs();
    float numberParam(String key);
    String textParam(String key);
    boolean boolParam(String key);
    ItemStack itemParam(String key);
    CompoundTag state();          // 上次检查点（副本）/ last checkpoint (copy)
    boolean sliceExpired();       // 可恢复契约的检查点 / resumable checkpoint
    ServerLevel level();          // 可为 null / nullable
    BlockPos hostPos();           // 可为 null / nullable
    long tick();
}

public interface CustomNodeResult {
    static CustomNodeResult done(float... outputs);
    static CustomNodeResult doneWithState(float[] outputs, CompoundTag state);
    static CustomNodeResult suspended(CompoundTag checkpoint);
}
```

- **线程**：求值回调永远在服务端主线程，由本模组求值循环调用；每宿主每 tick 至多一次。
  **Thread**: the callback always runs on the server main thread, invoked by this mod's evaluation
  loop; at most once per host per tick.
- **普通节点**：µs 级义务；连续超份额进处置梯子（告警 → 降频 → 熔断），日志带 modid+节点 id。
  **Ordinary nodes**: µs-scale obligation; overstays feed the ladder (warn → throttle → fuse), logs
  carry modid + node id.
- **可恢复重节点**：在循环边界检查 `sliceExpired()`，把进度写进 `suspended(...)` 的检查点
  （≤32KB）；求值器按独立预算池轮转推进，输出在完成时才写。
  **Resumable heavy nodes**: check sliceExpired() at loop boundaries and return a suspended
  checkpoint (≤32KB); the evaluator rotates them through an independent budget pool and outputs
  land only on completion.
- `done(...)` 无新状态 = 清除检查点；要保留状态用 `doneWithState(...)`。
  done() without new state clears the checkpoint; use doneWithState() to keep it.
- `level()`/`hostPos()` 在降级/测试环境可为 null——提供方必须空检并降级。
  level()/hostPos() may be null in degraded/test environments — providers must null-check.

### 3.4 注册与准入 / Registration and admission

```java
CustomNodes.register(schema, behavior);   // 构造期一次；重复 id 抛 ISE / once at construction
CustomNodes.admitToHost(nodeId, hostKey); // 注册 ≠ 准入 / registering is not admission
```

- **注册 ≠ 准入**：注册只让形状与行为存在；能否进某个宿主的图由该宿主的准入名单裁定
  （默认拒绝、显式登记）。
  **Registration is not admission**: registration only brings the shape and behavior into
  existence; a host's roster rules whether it may enter that host's graph (default deny, explicit
  enrolment).
- 本模组方块：`CustomNodes.HOST_BLUEPRINT`（蓝图机）。后续版本开放更多宿主键。
  This mod's blocks: `CustomNodes.HOST_BLUEPRINT` (blueprint). More host keys open later.
- 自声明宿主（宿主套件）：键命名空间须与本节点 id 一致（声明者收自己的节点）。
  Self-declared hosts (host suite): the key's namespace must match this node id's namespace.
- 装载兼容不经名单：旧档已在场的 id 由装载普查放行（提供方缺席时降级为占位壳）。
  Load tolerance bypasses the roster: ids already present in an old save pass via the load census
  (a missing provider degrades to a placeholder shell).

### 3.5 持久化与降级 / Persistence and degradation

- 节点状态是不透明 NBT blob，随图 save/load；提供方缺席时节点降级占位、图不损。
  Node state is an opaque NBT blob saved with the graph; a missing provider degrades the node and
  the graph survives.

---

## 4. 节点体部带自绘（客户端）/ Body-band painting (client-only)

```java
// 客户端初始化期 / at client setup:
CustomNodePainters.register("mymod:gauge", ctx -> {
    var c = ctx.canvas();
    c.fill(0, 0, ctx.bandWidth(), ctx.bandHeight(), 0xFF202020);
    float v = ctx.output(0);
    c.fill(2, 2, 2 + (int)((ctx.bandWidth() - 4) * v), ctx.bandHeight() - 2, 0xFF6FC3FF);
    if (ctx.detail()) c.text("v=" + v, 4, 4, 0xFFFFFFFF);
});
```

```java
public interface CustomNodePainter { void paint(CustomNodePaintContext ctx); }

public interface CustomNodePaintContext {
    String nodeId();
    int bandWidth(); int bandHeight();
    float zoom(); boolean detail(); long millis();
    float numberParam(String key); String textParam(String key);
    boolean boolParam(String key); ItemStack itemParam(String key);
    int outputCount(); float output(int index);   // 上一 tick 的输出 / previous tick outputs
    NodeCanvas canvas();
}

public interface NodeCanvas {
    void fill(int x0, int y0, int x1, int y1, int argb);
    void outline(int x0, int y0, int x1, int y1, int argb);
    void line(int x0, int y0, int x1, int y1, int argb);
    void text(String text, int x, int y, int argb);
}
```

- **画在哪**：只能画在 schema 声明的体部带内；引擎用裁剪兜住，带外不可见。标题/引脚/边框/编辑区
  与一切交互仍归本模组。
  **Where**: only inside the schema-declared band; the engine clips it. Title, pins, frame, edit
  area and every interaction stay with this mod.
- **注册时机**：客户端 setup；重复 id 抛 ISE。注册时不强校验 schema（跨模组 init 顺序不受控），
  首用缺席告警一次、画笔不生效。
  **Timing**: client setup; duplicate ids fail fast. Registration does not require the schema yet
  (cross-mod init order is uncontrolled); a missing schema warns once at first use and the painter
  stays inert.
- **失败隔离**：画笔抛异常只让本帧回退带背景，日志每会话一次。
  **Isolation**: an exception reverts the band to its background for the frame; one log per session.
- **性能**：每可见节点每帧一次；单节点超 0.5ms 告警一次；性能设置页有全局开关
  「自定义节点绘制」（默认开，`perf.custom_painters`）。
  **Performance**: once per visible node per frame; a single node over 0.5ms warns once; the
  Performance settings tab has a global toggle (default on, `perf.custom_painters`).
- **数据面**：参数 + 上一 tick 输出 + zoom/detail + 墙钟毫秒；渲染线程不得读写世界/发包/开线程。
  **Data**: params + previous-tick outputs + zoom/detail + wall-clock millis; the render thread must
  not touch the world, send packets or spawn threads.
- **上下文不得跨帧缓存**（实现侧复用同一实例）。
  **Never cache the context across frames** (the implementation reuses one instance).

---

## 5. 侧栏「方块」设置页（客户端）/ Sidebar Block settings pages (client-only)

```java
// 客户端初始化期 / at client setup:
BlockSettingsPanels.register("mymod:machine", new BlockSettingsPanel() {
    public String title() { return "Machine"; }
    public void build(BlockSettingsContext ctx, BlockSettingsUi ui) {
        if (!(ctx.blockEntity() instanceof MyMachine be)) return;
        ui.slider("Max power", 0f, 100f, 1f, be.maxPower(), v -> {
            be.setMaxPower(v);                    // 乐观写 / optimistic
            PacketDistributor.sendToServer(new SetMaxPowerPacket(be.getBlockPos(), v));
        });
        ui.toggle("Enabled", be.enabled(), on -> { /* ... */ });
    }
});
```

```java
public final class BlockSettingsPanels {
    public static void register(String blockId, BlockSettingsPanel panel);
}

public interface BlockSettingsPanel {
    String title();                                        // 入口行与页标题 / row + page title
    void build(BlockSettingsContext context, BlockSettingsUi ui);
}

public interface BlockSettingsContext {
    BlockPos pos();                 // 当前方块坐标 / the open block's position
    BlockEntity blockEntity();      // 客户端副本，可为 null / client copy, nullable
}

public interface BlockSettingsUi {
    void slider(String label, float min, float max, float step, float value, DoubleConsumer onChange);
    void toggle(String label, boolean value, Consumer<Boolean> onChange);
    void number(String label, float value, DoubleConsumer onChange);
    void text(String label, String value, Consumer<String> onChange);
    void button(String label, Runnable onClick);
    void separator();
}
```

- **归属**：按方块注册名（`modid:block`）匹配当前打开编辑器所处方块；一个方块可登记多个面板，
  同 id 下标题唯一（重复启动即炸）。入口行出现在侧栏「方块」板块，点击打开侧栏内页。
  **Ownership**: matched by the block registry name (`modid:block`) of the block whose editor is
  open; a block may register several panels, titles unique per block id (duplicates fail fast).
  Entry rows appear in the sidebar Block section; a click opens the in-sidebar page.
- **构建时机**：打开、尺寸变化、滚动都会重建控件树——闭包应捕获附属自己的状态对象。
  **Build timing**: open, resize and scroll rebuild the tree — closures should capture the addon's
  state object.
- **值域归附属**：控件是客户端 UI。引擎不持久化、不同步；回调里由附属写配置、发自己的包或只影响
  本端视觉。服务端权威参数走附属自己的协议。
  **Values belong to the addon**: the controls are client UI. The engine never persists or syncs;
  the callback writes config, sends the addon's own packet, or affects local visuals only.
  Server-authoritative parameters go through the addon's protocol.
- **交互**：页面可滚动（拇指拖动/轨道翻页/滚轮不缩放画布）；输入框聚焦时接管键盘，Enter 结束输入；
  返回键/Esc 回「方块」页；画布拖动不会带动页内滑动条。
  **Interaction**: the page scrolls (thumb drag, rail paging, the wheel does not zoom the canvas);
  a focused field takes keys, Enter ends editing; Back/Esc returns to the Block section; canvas
  drags never move the page's sliders.

---

## 6. 宿主套件 / Host suite

```java
// 第三方 BE 构造期 / at the third-party BE's construction:
HostGraphType spec = HostGraphType.of("mymod:machine",
        HostAdmission.of(HostCategory.VALUES, HostCategory.MATH_BASIC, HostCategory.CUSTOM),
        HostGraphType.EvalVariant.BASIC)
    .withLightRecompile()
    .withStopSlot(HostGraphType.StopSlot.AFTER_GRAPH_CHECK);
HostGraphHandle handle = HostGraphs.bind(this, spec, new HostGraphBehavior() {
    @Override public void afterEval(HostGraphHandle h) { /* seam 6 */ }
});

// tick / 生命周期 / NBT 各一行转发 / one line each:
handle.tick();
handle.save(tag, registries);
handle.load(tag, registries);
handle.onHostLoad();  handle.onHostChunkUnloaded();  handle.onHostRemoved();
```

- **声明面** `HostGraphType`：宿主键、准入偏好（类目集 + 排除 id）、求值档、编排偏差（轻量重编译、
  停机位等）。`bind` 即宿主键声明（`modid:name`，保留段禁用）。
  **Declaration** HostGraphType: host key, admission preference (categories + excluded ids),
  eval variant, orchestration deviations (light recompile, stop slot, ...). bind declares the key
  (`modid:name`, reserved namespaces refused).
- **缝面** `HostGraphBehavior`：11 个 tick 缝 + `stopBody`，全部 default（镜像蓝图基准）。
  **Seams** HostGraphBehavior: 11 tick seams + stopBody, all defaulted (the blueprint baseline).
- **引擎柄** `HostGraphHandle`：`tick()`、`save/load`、`onHostLoad/onHostChunkUnloaded/onHostRemoved`；
  图域对象不经第三方之手。
  **Handle** HostGraphHandle: tick/save/load/lifecycle; graph-domain objects never cross.
- **打开编辑器**：`HostGraphs.openEditor(BlockPos)`——client-only 钩子；专用服务器上抛 ISE。
  **Open editor**: HostGraphs.openEditor(BlockPos) — a client-only hook; throws on a dedicated
  server.
- **归属两路放行**（`admitToHost`）：本模组白名单键（如 `HOST_BLUEPRINT`）∪ 自声明键且命名空间
  与节点 id 一致。
  **Two-path ownership** (admitToHost): this mod's allowlist keys (e.g. HOST_BLUEPRINT) ∪ a
  self-declared key whose namespace matches the node id's.

---

## 7. 线程、预算与安全 / Threading, budget and safety

- 求值只在服务端主线程；客户端只消费求值快照。
  Evaluation runs on the server main thread only; the client consumes snapshots only.
- 普通节点独立记墙钟；重节点有独立预算池（默认 3ms/tick，可配）。
  Ordinary nodes are wall-clock tracked; heavy nodes get an independent budget pool (3ms/tick by
  default, configurable).
- `api` 包不得被服务端加载路径触碰客户端类型；`api.client` 引用客户端类型，只能用客户端入口注册。
  Server paths must not touch client types through `api`; `api.client` references client types and
  must only be registered from client entries.
- 单次永不返回的回调无法被抢占：那是信任模型失效级（与任何坏 tick 处理器同级），不在检查点的
  防护范围内。
  A callback that never returns cannot be preempted: that is a trust-model failure (the same class
  as any broken tick handler), outside the checkpoint's protection.

---

## 8. 快速清单 / Checklist

注册自定义节点 / Registering a custom node:

1. 构造期 `CustomNodes.register(schema, behavior)`。
2. 需要进本模组方块：`CustomNodes.admitToHost(id, CustomNodes.HOST_BLUEPRINT)`。
3. 需要自绘体部带：schema 里给 `CustomNodeUi` 的 `NodeBodySpec`，客户端 setup 注册画笔。
4. 需要侧栏设置页：客户端 setup 注册 `BlockSettingsPanels`，回调里写自己的设备并发自己的包。
5. 需要当图宿主：构造期 `HostGraphs.bind(...)`，右键用 `HostGraphs.openEditor(pos)`。

---

## 9. 相关文档 / Related documents

- 自定义节点与自绘缝的规划与决策：`docs/addon-node-kit-plan.md`
- 公开 API 探索与 D1–D10 决策：`docs/1.3.0-public-api-exploration.md`
- 宿主套件波 2 方案：`docs/host-suite-plan.md`
- 示例：`csc-example-addon`、`csc-electric-push`
