# CLAUDE.md — KonceptOS v4 完整开发指引

> 基于 KonceptOS_v4_complete.md（唯一权威实现规格）生成。

## 项目概述

KonceptOS 是基于形式概念分析（FCA）的 AI 编程工具。用户提供需求文档（spec），KonceptOS 引导 LLM 分解为模块和数据通道，逐个生成模块代码，组装成可运行产物。

核心数学结构：`K = (G, M, I)`
- G = objects = 模块（代码块）
- M = attributes = 数据通道（接口签名）
- I ⊆ G × M，每个模块对每个通道是 R / W / RW / 0

### v3 的核心失败

| v3 问题 | 根因 |
|---------|------|
| 命名漂移 | 通道名是字符串，改名传染所有引用方 |
| 信息无家可归 | 领域规则写在对象的 desc 里，删对象规则消失 |
| 契约模糊 | 签名只规定数据格式，不规定行为 |
| 验证无力 | 静态正则匹配抓不到行为错误 |

### v4 的核心思路

把信息按"变化频率"分成五层。下层动时上层不动；上层守住下层。

三个机制协同支撑信息守恒：
1. **注释概念格**：领域规则（laws）住在 Layer 2 的概念上，与对象生命周期解耦
2. **组合子风格**：模块连接靠类型签名，不靠字符串通道名
3. **依值类型论的简化版**：契约 = 数据格式（type）+ 行为命题（laws），验证 = 跑 check 函数

| v3 问题 | v4 机制 |
|---------|---------|
| 命名漂移 | Layer 1 不可变 ontology 符号 + Layer 3 内容哈希端口 |
| 信息无家可归 | Layer 2 概念上挂 laws |
| 契约模糊 | type + laws 联合验证 |
| 验证无力 | check 函数运行时跑实际数据 |
| 撕裂的全局视图 | 五层分别 commit，每层独立演化历史 |

## 五层架构

```
Layer 0  Spec                    原始需求文档（人写或 LLM 总结）
Layer 1  Domain Ontology         命名稳定的领域符号
Layer 2  Concept Lattice + Laws  概念格 + 可执行规则
Layer 3  Type-Indexed Ports      类型化端口（不用名字）
Layer 4  Module Implementations  模块代码
```

下层依赖上层。上层从不引用下层。每一层有自己的存储、自己的 commit。

### Layer 0: Spec

`project/spec/` 下的 markdown 文件。不属于 K。修改是显式操作（用户编辑 + `spec sync`），不自动传播，但标记上层为 stale。

### Layer 1: Domain Ontology

存储：`project/ontology.yaml`（单文件）

```yaml
version: "4.0"
frozen: false

symbols:
  $FIRE_PLAYER:
    description: "Fire-element character. Immune to lava. Dies in water or poison."
    spec_anchor: "spec/main.md#玩家角色:1"
    created_at: "2026-04-07T10:30:00Z"
    deprecated: false
    deprecated_reason: null
```

字段：description (str, 必须) / spec_anchor (str, 必须, 格式 `file#heading:paragraph_idx`) / created_at (ISO, 必须) / deprecated (bool, 必须) / deprecated_reason (str/null)

**符号命名规则**：`$` 开头，全大写下划线分隔，只允许字母数字下划线，全局唯一。

**不变量**：
- 符号 ID 创建后永不变（改名 = 创建新符号 + deprecate 旧的）
- 非 deprecated 符号必须有有效 spec_anchor
- 删除是禁止的——只能 deprecate

**操作**：`ontology extract` / `ontology add` / `ontology deprecate` / `ontology freeze` / `ontology show`

### Layer 2: Concept Lattice + Laws

存储：`project/concepts.yaml` + `project/laws/<law_id>.py`

```yaml
version: "4.0"

concepts:
  C_player_hazard_interaction:
    intent: [$PLAYER_DYNAMICS, $TERRAIN_GRID, $PLAYER_ALIVE_STATUS]
    laws:
      - id: fire_dies_in_water
        statement: "If a $FIRE_PLAYER is on a $WATER_TILE, alive becomes false within 1 frame"
        formal: |
          ∀ p ∈ players:
            if type(p) == $FIRE_PLAYER and tile_at(p.position) == $WATER_TILE
            then alive[p] == false
        check_file: "laws/fire_dies_in_water.py"
        spec_anchor: "spec/main.md#玩家角色:1"
        positive_example: "examples/fire_dies_in_water_pos.json"
        negative_example: "examples/fire_dies_in_water_neg.json"
        deprecated: false
    design_rationale: |
      Element-based hazard interaction is a core mechanic...
    parent_concepts: []
    child_concepts: []
    deprecated: false
```

概念字段：intent (list[symbol]) / laws (list[law]) / design_rationale (str) / parent_concepts / child_concepts / deprecated

Law 字段：id / statement / formal / check_file / spec_anchor / positive_example / negative_example / deprecated

**check 函数格式**：

```python
"""
Law: fire_dies_in_water
Statement: If a $FIRE_PLAYER is on a $WATER_TILE, alive becomes false within 1 frame
"""

SYMBOLS = {
    'FIRE_PLAYER': '$FIRE_PLAYER',
    'WATER_TILE': '$WATER_TILE',
}

def check(state):
    """
    Args: state dict with players, terrain, etc.
    Returns: list[str] violation messages (empty if law holds)
    """
    violations = []
    for player_id, player in state.get('players', {}).items():
        if player.get('type') != SYMBOLS['FIRE_PLAYER']:
            continue
        pos = player.get('position', {})
        row, col = pos.get('row'), pos.get('col')
        if row is None or col is None:
            continue
        terrain = state.get('terrain', [])
        if not (0 <= row < len(terrain)) or not (0 <= col < len(terrain[row])):
            continue
        tile = terrain[row][col]
        if tile == SYMBOLS['WATER_TILE'] and player.get('alive', True):
            violations.append(f"player {player_id} is FIRE on WATER_TILE at ({row},{col}) but alive=True")
    return violations
```

**check 函数约束**：
- 必须叫 `check`，接受单个 state 参数，返回 list[str]
- 顶部必须有 `SYMBOLS` 字典，引擎加载时验证值都是当前 ontology 中存在的符号
- **禁止硬编码 `$SYMBOL` 字符串字面量**——只能用 `SYMBOLS[...]`，引擎用 AST 检测

**positive/negative example**（JSON）：引擎加载 law 时自动跑 `check(positive.state)` 期望空，`check(negative.state)` 期望非空。不符合则 law 被标为 buggy。

**演化规则**：
- 允许：添加新概念、添加新 law、添加偏序关系、标记 deprecated
- 禁止：物理删除概念或 law、修改现有 law 的 formal 或 check（必须 deprecate 旧的 + 新增）

### Layer 3: Type-Indexed Ports

存储：`project/ports.yaml`

```yaml
version: "4.0"

ports:
  - id: "port_3f9a2b8c"    # 内容哈希前 8 字符
    semantic_tag: $PLAYER_DYNAMICS
    type:
      kind: Record
      key_type: { kind: Primitive, name: PlayerId }
      value_type:
        kind: Object
        fields:
          type: { kind: Symbol }
          position: { kind: Object, fields: { row: { kind: Primitive, name: int }, col: { kind: Primitive, name: int } } }
          velocity: { kind: Object, fields: { vx: { kind: Primitive, name: number }, vy: { kind: Primitive, name: number } } }
          alive: { kind: Primitive, name: bool }
          grounded: { kind: Primitive, name: bool }
    aliases: ["player_states"]
    derived_from_concept: C_player_dynamics
```

**type 系统 kind 枚举**：Primitive / Symbol / Object / Record / Array / Array2D / Tuple / Optional / Union

**端口 ID 计算**：

```python
def compute_port_id(semantic_tag: str, type_def: dict) -> str:
    canonical = json.dumps({"tag": semantic_tag, "type": type_def}, sort_keys=True, separators=(',', ':'))
    return "port_" + hashlib.sha256(canonical.encode()).hexdigest()[:8]
```

ID 完全由内容决定。改 type/semantic_tag → 新 ID。改 alias 不影响 ID。

**约束**：端口 type 必须由概念 intent 推导；同一 semantic_tag 只能出现一次；aliases 不参与匹配逻辑。

### Layer 4: Module Implementations

存储：`project/modules.yaml` + `project/modules/<ModuleName>.js`

```yaml
version: "4.0"

modules:
  PhysicsEngine:
    implements_concepts: [C_player_dynamics, C_collision_resolution]
    inputs: [$PLAYER_DYNAMICS, $TERRAIN_GRID]
    outputs: [$PLAYER_DYNAMICS]
    code_file: "modules/PhysicsEngine.js"
    code_status: "verified"    # none / draft / verified / stale
    last_verified_at: "2026-04-07T11:00:00Z"
    last_verified_against:
      ontology: "ontology_v3"
      concepts: "concepts_v5"
      ports: "ports_v2"
    law_check_results:
      gravity_applied: pass
      collision_resolved: pass
```

**模块代码格式**：

```javascript
// KonceptOS module: PhysicsEngine
// implements: C_player_dynamics, C_collision_resolution
// inputs:  [0]=$PLAYER_DYNAMICS, [1]=$TERRAIN_GRID
// outputs: [0]=$PLAYER_DYNAMICS

export default {
  name: "PhysicsEngine",
  init(inputs) {
    return { [0]: inputs[0] };
  },
  update(inputs, controls, dt) {
    const players = inputs[0];
    const terrain = inputs[1];
    // ... physics logic ...
    return { [0]: updated };
  }
};
```

**代码约束**：
- `init(inputs)` 和 `update(inputs, controls, dt)` 是必须方法
- 输入靠位置参数 `inputs[i]`，输出是 `{ [i]: value }` 对象
- **禁止 `state.read/write`、`addEventListener`、`createElement`、`getElementById`、`window.*`**
- 必须能在 sandboxed JS 环境中执行

**code_status 状态机**：`none → draft → verified → stale`

## 演化历史：树而非 DAG

每个节点最多一个父亲。不支持 merge，支持 fork + goto。

### Commit 数据结构

```python
class Commit:
    id: str                      # 哈希 ID
    parent: Optional[str]        # 唯一父亲（None = 根节点）
    layer: int                   # 0..4，标识修改的层
    timestamp: float
    description: str
    state: dict                  # 这一层的完整快照（非增量）
    upper_refs: dict[int, str]   # {layer_idx: commit_id}
```

- `upper_refs` 记录 commit 时所有上层的状态引用，用于 goto 时完整恢复五层
- 下层不记录——goto 到旧 commit 时下层清空标记为"需重新生成"

存储：`project/.konceptos/dag.json`

### 演化操作

```
commit <description>          创建新节点
fork <description>            同 commit，显式表达新分支
goto <commit_id>              跳到任意节点（恢复所有五层状态）
undo                          跳到父亲
log                           根到当前的路径
tree                          完整树
prune <commit_id>             删除分支（递归删除后代）
diff <a> <b>                  两个 commit 差异
```

### goto 语义

goto 时检查所有下层是否引用了已不存在的概念/符号，若有则强制清空下层，标记"需要重新生成"，警告用户。

## Phase 工作流

| Phase | 输入 | 输出 | LLM 上下文 |
|-------|------|------|-----------|
| 1 | spec/ | ontology.yaml | spec 全文 |
| 2 | ontology.yaml | concepts.yaml + laws/*.py | ontology + spec 段落 |
| 3 | concepts.yaml | ports.yaml + modules.yaml | concepts + ontology |
| 4 | modules.yaml | modules/*.js | 单个模块的概念 + 端口 |
| 5 | modules/*.js + framework/ | output/main.html | 不调用 LLM，纯机械组装 |

每个 phase 完成后：自动 commit → 显示总结 → 暂停等 `[c]ontinue / [e]dit / [r]egenerate`

### Phase 1: Spec → Ontology

LLM 从 spec 抽取 `$UPPER_SNAKE_CASE` 符号（实体 + 关键参数如 `$GRAVITY`, `$MOVE_SPEED`），每个带 description 和 spec_anchor。

### Phase 2: Ontology → Concepts + Laws

LLM 设计概念格。**按功能分组，不按实体分组**：

```
正确: C_player_dynamics, C_player_hazard, C_collectibles
错误: C_fire_player, C_water_player, C_lava_pool
```

每个概念 1-5 条 laws。LLM 先输出概念 + laws 的 statement/formal，然后引擎对每条 law 单独再调 LLM 生成 check 函数 + positive/negative example。引擎自动跑 check 验证示例正确性。

### Phase 3: Concepts → Modules + Ports

LLM 设计模块（每个实现 1-3 个概念）。每个概念必须被恰好一个模块实现。引擎自动计算端口内容哈希作 ID。输出 law 依赖排序。

### Phase 4: Implementation

按 law 依赖顺序逐个生成模块代码。每个模块独立 LLM 调用（上下文 O(1)，与项目规模无关）。

生成后立即验证：
1. **静态检查**：禁止 `state.read/write`、`addEventListener`、DOM API；要求 `init(inputs)` / `update(inputs, controls, dt)` / `export default`
2. **JS 沙箱执行**：加载模块，跑 init + update
3. **Law check**：对每条相关 law，用 positive_example 构造输入 → 跑模块 → 用 check 函数验证输出

**Law 违反时**：

```
Options:
  [r] Regenerate module with violation feedback
  [e] Manually edit code
  [s] Show full module code
  [l] Show law details
  [b] Mark law as buggy and skip
  [a] Abort phase 4
```

选 `r` 时 prompt 加入违反详情 + 上次代码，让 LLM 修正。

### Phase 5: Assembly

纯机械组装。读 `framework/` 模板 + 所有模块代码，按 law 依赖顺序排列，替换占位符 `<!--FRAMEWORK-->` / `<!--MODULES-->` / `<!--WIRING-->`，输出 `output/main.html`。

**framework/ 目录**：`framework.js`（运行时） + `assemble_template.html`（HTML 模板） + `config.yaml`。运行时提供 `Konceptos.registerModule()` / `Konceptos.init()` / `Konceptos.update()` 引擎。

## 验证机制

### 静态检查

```python
FORBIDDEN_PATTERNS = [
    (r"state\.read\s*\(", "uses state.read"),
    (r"state\.write\s*\(", "uses state.write"),
    (r"addEventListener\s*\(", "uses addEventListener"),
    (r"document\.createElement", "uses createElement"),
    (r"document\.getElementById", "uses getElementById"),
    (r"\bwindow\.", "uses window object"),
]
REQUIRED_PATTERNS = [
    (r"\binit\s*\(\s*inputs\s*\)", "missing init(inputs)"),
    (r"\bupdate\s*\(\s*inputs\s*,\s*controls\s*,\s*dt\s*\)", "missing update(inputs, controls, dt)"),
    (r"\bexport\s+default\b", "missing export default"),
]
```

### check 函数硬编码检测

用 Python AST 扫描，任何 `$` 开头的字符串字面量都拒绝：

```python
for node in ast.walk(tree):
    if isinstance(node, ast.Constant) and isinstance(node.value, str):
        if node.value.startswith('$') and len(node.value) > 1:
            reject()
```

### JS 沙箱

用 PyMiniRacer（V8）或 quickjs 执行模块代码。把 ES module 转 CommonJS 形式加载。

## 命令行接口

### 一次性命令

```
konceptos init <project_dir> [--template canvas2d]
konceptos extract-ontology          # Phase 1
konceptos design-concepts           # Phase 2
konceptos design-modules            # Phase 3
konceptos impl [<module_name>]      # Phase 4（无参数 = impl all）
konceptos verify [--module <name>] [--law <id>]
konceptos assemble [--output <path>] # Phase 5
konceptos auto                       # 全 5 phase
konceptos repl                       # 交互式
```

### REPL 命令

```
# 查看
ontology [<symbol>]          concepts              concept <id>
ports [<id_or_tag>]          modules [<name>]       law <id>

# 编辑
ontology add/deprecate/freeze
concept add <id>             law add/deprecate
port add                     module add

# Phase
phase1-5 / extract-ontology / design-concepts / design-modules / impl / assemble
verify [<module>]            auto

# 树
commit <desc>    fork <desc>    goto <id>    undo
log              tree           prune <id>   diff <a> <b>

# LLM 调试
llm last         llm prompt     llm regenerate

# 文件
save    load    status    help    quit
```

## 文件结构

### 项目目录

```
my_project/
  spec/                        # Layer 0
    main.md
  ontology.yaml                # Layer 1
  concepts.yaml                # Layer 2
  laws/                        # Layer 2 的 check 函数
    fire_dies_in_water.py
  examples/                    # law 的 positive/negative 示例
    fire_dies_in_water_pos.json
    fire_dies_in_water_neg.json
  ports.yaml                   # Layer 3
  modules.yaml                 # Layer 3（模块声明）
  modules/                     # Layer 4
    PhysicsEngine.js
  framework/                   # 目标平台运行时
    framework.js
    assemble_template.html
    config.yaml
  output/                      # Phase 5 产物
    main.html
  .konceptos/
    dag.json                   # 演化历史
    config.yaml                # 项目配置
    cache/                     # LLM 调用缓存
```

### KonceptOS 源码结构

```
konceptos_v4/
  __init__.py / __main__.py
  cli.py                       # 命令行 + REPL

  layers/
    layer0_spec.py             # spec 加载、anchor 解析
    layer1_ontology.py         # ontology.yaml 读写验证
    layer2_concepts.py         # concepts.yaml 读写、laws 加载
    layer3_ports.py            # ports.yaml 读写、type 哈希
    layer4_modules.py          # modules.yaml + 模块代码

  phases/
    phase1_extract_ontology.py
    phase2_design_concepts.py
    phase3_design_modules.py
    phase4_impl_modules.py
    phase5_assemble.py

  evolution/
    tree.py                    # Commit、树操作
    storage.py                 # dag.json 读写

  verify/
    static_check.py            # 模块代码静态检查
    law_runner.py              # 加载执行 check 函数
    js_sandbox.py              # JS 沙箱（PyMiniRacer / quickjs）

  llm/
    client.py                  # OpenRouter API
    prompts.py                 # prompt 模板

  util/
    yaml_io.py / hashing.py / colors.py / json_extract.py

  templates/canvas2d/          # 内置项目模板
    framework.js / assemble_template.html / config.yaml
```

## 配置

项目配置 `project/.konceptos/config.yaml`：

```yaml
version: "4.0"
llm:
  provider: openrouter
  model: anthropic/claude-opus-4-6
  api_key_env: OPENROUTER_API_KEY
  max_tokens: 128000
framework:
  template: canvas2d
phases:
  phase1-3: { auto_continue: false }
  phase4: { auto_continue: true, max_retries_per_module: 3 }
  phase5: { auto_continue: true }
verification:
  strict_static_check: true
  strict_law_check: true
```

全局配置 `~/.konceptos/config.yaml`，环境变量 `OPENROUTER_API_KEY` (必须) / `OPENROUTER_MODEL` / `KONCEPTOS_PROJECT` / `KONCEPTOS_NO_COLOR`。

## 实现里程碑

分四个 milestone，每个完成后都有可用产物：

**M1: Ontology 层（1-2 周）**
- Layer 0 + 1，`extract-ontology` / `ontology show/add/deprecate/freeze`，简单树结构
- 实现顺序：yaml_io → hashing → layer1_ontology → tree → llm/client → prompts → phase1 → cli

**M2: Concept Laws（2-3 周）**
- Layer 2，concepts.yaml，laws 只有 statement 不可执行
- 实现顺序：layer2_concepts → phase2 → cli 扩展

**M3: 可执行 Laws（3-4 周）**
- check 函数 + positive/negative example + JS 沙箱 + impl 后自动跑 laws
- 实现顺序：js_sandbox → law_runner → static_check

**M4: 类型化端口 + 完整流程（4-6 周）**
- Layer 3 + 4，完整 phase 1-5，`auto` 命令
- 验证标准：跑通完整森林冰火人项目

## 已知陷阱

| 陷阱 | 症状 | 应对 |
|------|------|------|
| LLM 截断 | YAML 不完整 | 检查 finish_reason=length，不自动续写，让用户 retry |
| LLM 不遵守格式 | 输出带 markdown 围栏/preamble | prompt 强调 ONLY YAML，解析时容错剥离 |
| Layer 4 命名漂移 | 代码出现 `state.read('xxx')` | 静态检查拒绝，重试 3 次失败则人介入 |
| check 函数硬编码符号 | 写 `'$FIRE_PLAYER'` 而非 `SYMBOLS[...]` | AST 检测 `$` 开头字符串，拒绝加载 |
| 端口 type 太宽 | `Object` 不指定 fields | prompt 要求穷尽 fields |
| 概念偏序成环 | 循环 parent_concepts | 每次修改偏序跑环检测 |
| goto 后下层不一致 | 旧 commit 下层引用已不存在的概念 | 强制清空下层，警告用户重新生成 |
| framework/ 缺失 | Phase 5 失败 | `init` 强制 `--template`，从 templates/ 复制 |

## 信息守恒保证

```
Layer 0  spec 不自动修改，修改是显式操作
Layer 1  ontology 符号不可物理删除，只能 deprecate
Layer 2  laws 不可修改只能新增 + deprecate 旧的
Layer 3  端口 ID 是内容哈希，结构变 → ID 变 → 引用方知道
Layer 4  模块代码必须通过所有相关 laws 的 check 函数
```

```
改 Layer 4 → 跑 Layer 2 的 laws → 通过/拒绝
改 Layer 3 → 影响 Layer 4 接口 → 必须重 impl
改 Layer 2 → 影响 Layer 4 验证 → 可能需重 impl
改 Layer 1 → 影响 Layer 2/3/4 引用 → warn
改 Layer 0 → Layer 1 标记 stale → 人决定是否重抽
```

## 核心原则

> 把信息从"会被删除的地方"移到"分层结构上"，让信息守恒由结构强制执行，而不是依赖人的记忆。

```
v3: 改 K 结构 → 信息住在被改的地方 → 信息消失 → 没人知道
v4: 改 Layer N → 信息住在 Layer M (M<N) → Layer M 约束验证 Layer N → 不通过则报警
```

v4 不消除错误，但让所有错误集中在 Phase 2——一个早期、低成本、可审核的阶段。一旦 Phase 2 通过，后面基本不需要人介入。

如有疑问，按"v4 的精神"判断：**信息住在不会被删的地方，验证由结构强制**。
