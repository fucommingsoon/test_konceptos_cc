# KonceptOS v4 — 完整构建规格

> 本文档是 KonceptOS v4 的**唯一权威实现规格**。一个新的 LLM 对话或 Claude Code 实例只需要这份文档就能从零实现完整的 v4，不需要读 v3 源码或任何其他文档。
>
> 文档目标：每一处设计决策、每一个数据结构、每一个命令、每一段关键算法都明确写出。读者拿到这份文档后可以立即开始写代码，不会卡在"这里到底应该怎么做"。

---

## 第 0 部分 — 项目背景

### 0.1 KonceptOS 是什么

KonceptOS 是一个基于形式概念分析（FCA）的 AI 编程工具。用户提供需求文档（spec），KonceptOS 引导 LLM 把它分解为模块和数据通道，然后让 LLM 逐个生成模块代码，最后组装成可运行的产物。

核心数学结构：K = (G, M, I)
- G = objects = 模块（代码块）
- M = attributes = 数据通道（接口签名）
- I ⊆ G × M = incidence，告诉每个模块对每个通道是 R / W / RW / 0（无关）

### 0.2 v3 的核心失败

v3 让 LLM 在单层 K 上反复编辑（增删对象、改通道、impl 模块）。实测发现的根因是**信息住在会被删除的地方**：

```
v3 的问题            根因
─────────────────    ──────────────────────────────
命名漂移             通道名是字符串，改名传染所有引用方
信息无家可归         领域规则写在对象的 desc 里，删对象规则消失
契约模糊             签名只规定数据格式，不规定行为
验证无力             静态正则匹配抓不到行为错误
```

具体测试案例：森林冰火人游戏，跑了多次，每次都失败：
- 一次因为 LLM 把 FireBoy 删掉重构成 PlayerController，"火男碰水死"规则一起消失
- 一次因为通道叫 fire_boy 但下游模块写成 fireboy，运行时全空
- 一次因为 verify 通过了但实际跑起来玩家走得太慢，spec 里"4 px/frame"完全没人记录

### 0.3 v4 的核心思路

把信息按"变化频率"分成五层。下层动时上层不动；上层守住下层。

```
Layer 0  Spec                  原始需求文档（人写或 LLM 总结）
Layer 1  Domain Ontology       命名稳定的领域符号
Layer 2  Concept Lattice + Laws 概念格 + 可执行规则
Layer 3  Type-Indexed Ports     类型化端口（不用名字）
Layer 4  Module Implementations 模块代码
```

三个机制协同支撑信息守恒：

1. **注释概念格**：领域规则（laws）住在 Layer 2 的概念上，与对象生命周期解耦
2. **组合子风格**：模块连接靠类型签名，不靠字符串通道名
3. **依值类型论的简化版**：契约 = 数据格式（type）+ 行为命题（laws），验证 = 跑 check 函数

### 0.4 v4 解决了哪些 v3 问题

| v3 问题 | v4 机制 |
|---------|---------|
| 命名漂移 | Layer 1 的不可变 ontology 符号 + Layer 3 的内容哈希端口 |
| 信息无家可归 | Layer 2 的概念上挂 laws |
| 契约模糊 | type + laws 联合验证 |
| 验证无力 | check 函数运行时跑实际数据 |
| 撕裂的全局视图 | 五层分别 commit，每层独立的演化历史 |

---

## 第 1 部分 — 五层架构详解

每一层有自己的存储格式、自己的演化命令、自己的不变量。本节给出每层的完整数据模型。

### 1.1 Layer 0: Spec

**存储**：`project/spec/` 目录下的 markdown 文件。允许多文件。

**格式**：纯 markdown，无任何 KonceptOS 特定语法。

**约束**：
- 这一层不属于 K
- 修改 spec 是显式操作（用户编辑文件 + 运行 `spec sync`）
- spec 修改不会自动传播到 Layer 1+，但会标记上层为 "stale"

**示例**：
```
project/
  spec/
    main.md
    physics.md
    ui.md
```

每个 .md 文件可以用 markdown 标题分段。Layer 1 的 spec_anchor 字段会指向具体的 `file#section:paragraph` 位置。

### 1.2 Layer 1: Domain Ontology

**存储**：`project/ontology.yaml`（单文件）

**完整数据结构**：

```yaml
version: "4.0"
frozen: false   # true 表示已冻结，修改需要 --force

symbols:
  $FIRE_PLAYER:
    description: "Fire-element character. Immune to lava. Dies in water or poison."
    spec_anchor: "spec/main.md#玩家角色:1"
    created_at: "2026-04-07T10:30:00Z"
    deprecated: false
    deprecated_reason: null
  
  $WATER_PLAYER:
    description: "Water-element character. Immune to water. Dies in lava or poison."
    spec_anchor: "spec/main.md#玩家角色:2"
    created_at: "2026-04-07T10:30:00Z"
    deprecated: false
    deprecated_reason: null
  
  $LAVA_TILE:
    description: "Tile type that kills $WATER_PLAYER on contact."
    spec_anchor: "spec/main.md#关卡元素:2"
    created_at: "2026-04-07T10:30:00Z"
    deprecated: false
    deprecated_reason: null
```

**字段定义**：

| 字段 | 类型 | 必须 | 说明 |
|------|------|------|------|
| `description` | str | 是 | 符号代表什么，2-5 句话。可以引用其他符号（如 `$WATER_PLAYER`） |
| `spec_anchor` | str | 是 | 指向 spec 文件中的具体位置，格式 `file#heading:paragraph_idx` |
| `created_at` | ISO 时间 | 是 | 创建时间 |
| `deprecated` | bool | 是 | 是否已弃用，默认 false |
| `deprecated_reason` | str/null | 否 | 弃用理由 |

**符号命名规则**：
- 必须以 `$` 开头
- 全大写，下划线分隔（`$FIRE_PLAYER`，不是 `$FirePlayer`）
- 只允许字母、数字、下划线
- 全局唯一

**不变量**：
1. 创建后符号 ID 永远不变（改名 = 创建新符号 + deprecate 旧的）
2. 每个非 deprecated 符号必须有有效的 spec_anchor
3. 删除符号是禁止的——只能 deprecate

**操作命令**：
- `ontology extract` — 从 spec 自动抽取（LLM 调用）
- `ontology add <symbol> <description>` — 手动添加
- `ontology deprecate <symbol> <reason>` — 标记弃用
- `ontology freeze` — 冻结（之后所有修改需要 --force）
- `ontology show [symbol]` — 显示

### 1.3 Layer 2: Concept Lattice + Laws

**存储**：
- `project/concepts.yaml` — 概念元数据
- `project/laws/<law_id>.py` — 每条 law 一个 Python 文件

**完整数据结构** (concepts.yaml)：

```yaml
version: "4.0"

concepts:
  C_player_hazard_interaction:
    intent:
      - $PLAYER_DYNAMICS
      - $TERRAIN_GRID
      - $PLAYER_ALIVE_STATUS
    
    laws:
      - id: fire_dies_in_water
        statement: "If a $FIRE_PLAYER is on a $WATER_TILE, alive becomes false within 1 frame"
        formal: |
          ∀ p ∈ players:
            if type(p) == $FIRE_PLAYER 
            and tile_at(p.position) == $WATER_TILE
            then alive[p] == false
        check_file: "laws/fire_dies_in_water.py"
        spec_anchor: "spec/main.md#玩家角色:1"
        positive_example: "examples/fire_dies_in_water_pos.json"
        negative_example: "examples/fire_dies_in_water_neg.json"
        deprecated: false
      
      - id: water_dies_in_lava
        statement: "If a $WATER_PLAYER is on a $LAVA_TILE, alive becomes false within 1 frame"
        formal: ...
        check_file: "laws/water_dies_in_lava.py"
        spec_anchor: "spec/main.md#玩家角色:2"
        positive_example: "examples/water_dies_in_lava_pos.json"
        negative_example: "examples/water_dies_in_lava_neg.json"
        deprecated: false
    
    design_rationale: |
      Element-based hazard interaction is a core mechanic that
      distinguishes this from generic platformers. Separating it
      from physics allows different element rules without changing
      collision logic.
    
    parent_concepts: []
    child_concepts: []
    deprecated: false
```

**字段定义** (concept)：

| 字段 | 类型 | 必须 | 说明 |
|------|------|------|------|
| `intent` | list[symbol] | 是 | 这个概念关心的 ontology 符号集合 |
| `laws` | list[law] | 是 | 这个概念上必须为真的命题 |
| `design_rationale` | str | 是 | 这个概念存在的设计理由（人读） |
| `parent_concepts` | list[concept_id] | 是 | 父概念（更一般），偏序关系 |
| `child_concepts` | list[concept_id] | 是 | 子概念（更特化），偏序关系 |
| `deprecated` | bool | 是 | 默认 false |

**字段定义** (law)：

| 字段 | 类型 | 必须 | 说明 |
|------|------|------|------|
| `id` | str | 是 | law 唯一 ID（snake_case） |
| `statement` | str | 是 | 人类可读的陈述，引用 ontology 符号 |
| `formal` | str | 是 | 形式化表达（伪数学符号或 DSL） |
| `check_file` | str | 是 | check 函数的 Python 文件路径 |
| `spec_anchor` | str | 是 | spec 出处 |
| `positive_example` | str | 是 | 满足 law 的状态示例（JSON 文件路径） |
| `negative_example` | str | 是 | 违反 law 的状态示例 |
| `deprecated` | bool | 是 | 默认 false |

**check 函数格式** (laws/fire_dies_in_water.py)：

```python
"""
Law: fire_dies_in_water
Statement: If a $FIRE_PLAYER is on a $WATER_TILE, alive becomes false within 1 frame
"""

# Symbol bindings — these are populated from ontology.yaml at load time
# Code uses these as constants. Engine guarantees they match the current ontology.
SYMBOLS = {
    'FIRE_PLAYER': '$FIRE_PLAYER',
    'WATER_TILE': '$WATER_TILE',
}


def check(state):
    """
    Check if the law holds on a given state.
    
    Args:
        state: dict with the following keys:
          - players: dict[str, dict] — player_id → {type, position, alive, ...}
          - terrain: 2D list of tile types (strings, ontology symbols)
          - <other ports as needed>
    
    Returns:
        list[str]: violation messages (empty if law holds)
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
            violations.append(
                f"player {player_id} is FIRE on WATER_TILE at ({row},{col}) but alive=True"
            )
    return violations
```

**约束**：
- check 函数必须叫 `check`，必须接受单个 state 参数，必须返回 list[str]
- 函数顶部必须有 `SYMBOLS` 字典，引擎在加载时验证字典里的值都是当前 ontology 中存在的符号
- 函数体只能用 `SYMBOLS[...]` 引用符号，不能直接写硬编码字符串（引擎用静态分析检测）

**positive_example 和 negative_example 的格式** (examples/fire_dies_in_water_pos.json)：

```json
{
  "description": "fire player on water tile, correctly dead",
  "state": {
    "players": {
      "p1": {
        "type": "$FIRE_PLAYER",
        "position": { "row": 5, "col": 3 },
        "alive": false
      }
    },
    "terrain": [
      ["$EMPTY", "$EMPTY", "$EMPTY", "$EMPTY"],
      ["$EMPTY", "$EMPTY", "$EMPTY", "$EMPTY"],
      ["$EMPTY", "$EMPTY", "$EMPTY", "$EMPTY"],
      ["$EMPTY", "$EMPTY", "$EMPTY", "$EMPTY"],
      ["$EMPTY", "$EMPTY", "$EMPTY", "$EMPTY"],
      ["$EMPTY", "$EMPTY", "$EMPTY", "$WATER_TILE"]
    ]
  }
}
```

引擎在加载 law 时，自动跑 `check(positive.state)` 期望返回 `[]`，跑 `check(negative.state)` 期望返回非空。如果不符合预期，law 本身被标记为 buggy，禁止使用。

**演化规则**：
```
允许：
  - 添加新概念
  - 添加新 law 到现有概念
  - 添加偏序关系（parent_concepts/child_concepts）
  - 标记概念或 law 为 deprecated

禁止：
  - 物理删除概念或 law
  - 修改现有 law 的 formal 或 check（必须 deprecate 旧的 + 新增）
```

### 1.4 Layer 3: Type-Indexed Ports

**存储**：`project/ports.yaml`

**完整数据结构**：

```yaml
version: "4.0"

ports:
  - id: "port_3f9a2b8c"   # 内容哈希前 8 字符
    semantic_tag: $PLAYER_DYNAMICS
    type:
      kind: Record
      key_type:
        kind: Primitive
        name: PlayerId
      value_type:
        kind: Object
        fields:
          type:
            kind: Symbol     # 引用 ontology 符号
          position:
            kind: Object
            fields:
              row: { kind: Primitive, name: int }
              col: { kind: Primitive, name: int }
          velocity:
            kind: Object
            fields:
              vx: { kind: Primitive, name: number }
              vy: { kind: Primitive, name: number }
          alive: { kind: Primitive, name: bool }
          grounded: { kind: Primitive, name: bool }
    aliases:
      - "player_states"
      - "p_state"
    derived_from_concept: C_player_dynamics
    
  - id: "port_8c4d1e0a"
    semantic_tag: $TERRAIN_GRID
    type:
      kind: Array2D
      element_type:
        kind: Symbol
      dimensions:
        rows: 30
        cols: 40
    aliases:
      - "tile_map"
      - "grid"
    derived_from_concept: C_terrain
```

**type 系统的 kind 枚举**：

| kind | 字段 | 说明 |
|------|------|------|
| `Primitive` | `name`: int/number/bool/string | 基础类型 |
| `Symbol` | (none) | ontology 符号本身作为值 |
| `Object` | `fields`: dict[str, type] | 固定字段的对象 |
| `Record` | `key_type`: type, `value_type`: type | 字典/键值对 |
| `Array` | `element_type`: type | 一维数组 |
| `Array2D` | `element_type`: type, `dimensions`: {rows, cols} | 二维数组 |
| `Tuple` | `elements`: list[type] | 固定长度元组 |
| `Optional` | `inner`: type | 可空 |
| `Union` | `variants`: list[type] | 联合类型 |

**端口 ID 的生成**：

```python
def compute_port_id(semantic_tag: str, type_def: dict) -> str:
    canonical = json.dumps(
        {"tag": semantic_tag, "type": type_def},
        sort_keys=True, separators=(',', ':')
    )
    return "port_" + hashlib.sha256(canonical.encode()).hexdigest()[:8]
```

ID 完全由内容决定。改 type 或 semantic_tag → ID 变 → 引擎认为是新端口。改 alias 不影响 ID。

**约束**：
- 端口的 type 必须由概念的 intent 推导（不能凭空创建）
- 同一个 semantic_tag 在 ports.yaml 中只能出现一次
- aliases 是给人看的，不参与任何匹配逻辑

### 1.5 Layer 4: Module Implementations

**存储**：
- `project/modules.yaml` — 模块元数据
- `project/modules/<ModuleName>.js` — 每个模块一个代码文件

**modules.yaml 完整数据结构**：

```yaml
version: "4.0"

modules:
  PhysicsEngine:
    implements_concepts:
      - C_player_dynamics
      - C_collision_resolution
    
    inputs:    # 从 implements_concepts 自动推导，但显式列出便于人审
      - $PLAYER_DYNAMICS
      - $TERRAIN_GRID
    outputs:
      - $PLAYER_DYNAMICS
    
    code_file: "modules/PhysicsEngine.js"
    code_status: "verified"   # none / draft / verified / stale
    
    last_verified_at: "2026-04-07T11:00:00Z"
    last_verified_against:
      ontology: "ontology_v3"
      concepts: "concepts_v5"
      ports: "ports_v2"
    
    law_check_results:
      gravity_applied: pass
      collision_resolved: pass
```

**模块代码文件格式** (modules/PhysicsEngine.js)：

```javascript
// KonceptOS module: PhysicsEngine
// implements: C_player_dynamics, C_collision_resolution
// inputs:  [0]=$PLAYER_DYNAMICS, [1]=$TERRAIN_GRID
// outputs: [0]=$PLAYER_DYNAMICS

export default {
  name: "PhysicsEngine",
  
  init(inputs) {
    // inputs[0] is $PLAYER_DYNAMICS (Record<PlayerId, ...>)
    // inputs[1] is $TERRAIN_GRID (Array2D<Symbol>)
    return {
      // initial output values, in order matching outputs declaration
      [0]: inputs[0]   // pass through unchanged
    };
  },
  
  update(inputs, controls, dt) {
    const players = inputs[0];
    const terrain = inputs[1];
    
    const updated = {};
    for (const [pid, p] of Object.entries(players)) {
      // ... physics logic ...
      updated[pid] = { ...p, /* updated fields */ };
    }
    
    return {
      [0]: updated   // output $PLAYER_DYNAMICS
    };
  }
};
```

**约束**：
- `init` 和 `update` 是必须方法
- 输入靠位置参数 `inputs[i]`，i 对应 `inputs` 列表中的位置
- 输出是一个对象，键是数字索引，对应 `outputs` 列表中的位置
- **代码里禁止出现字符串通道名**（引擎用静态分析检查；如果发现 `state.read('xxx')` 这种调用，拒绝接受）
- **代码里禁止 `addEventListener`、`createElement` 等 DOM 操作**——所有交互通过 controls 参数传入
- 代码必须能在 sandboxed JavaScript 环境中执行（用于跑 law check）

**code_status 状态机**：
```
none      → 还没生成
draft     → 已生成，未验证
verified  → 已通过所有 law check
stale     → 它依赖的 port/concept 改了，需要重 impl
```

---

## 第 2 部分 — 演化历史：树而非 DAG

### 2.1 设计决策

v4 的演化历史是**树**，每个节点最多一个父亲。理由：

| Layer | 不可 merge 的原因 |
|-------|------------------|
| 0 spec | 文本能合，但 merge 后必须重新生成所有上层 → 等同新建一棵树 |
| 1 ontology | 同名不同义冲突无解；同义不同名难检测 |
| 2 concepts | 偏序传递性导致意外冲突 |
| 3 ports | 内容哈希让"同一端口"的概念不存在 |
| 4 modules | 依值类型约束让代码 merge 不安全 |

不支持 merge。支持 fork（探索两条路）和 goto（任意节点跳转）。

### 2.2 Commit 数据结构

```python
class Commit:
    id: str                      # 哈希 ID
    parent: Optional[str]        # 唯一父亲（None 表示根节点）
    layer: int                   # 0..4，标识修改的层
    timestamp: float             # 创建时间
    description: str             # 用户提供的描述
    
    # 这次 commit 后的完整状态（不是 diff）
    state: dict                  # 这一层的完整内容
    
    # 上层在这次 commit 时的状态引用
    upper_refs: dict[int, str]   # {layer_idx: commit_id}
```

**关键字段说明**：

- `parent`：如果是 fork，parent 指向 fork 源；如果是普通 commit，parent 指向上一个 commit
- `layer`：表明这次 commit 修改了哪一层（spec、ontology、concepts、ports、modules）
- `state`：这一层的完整快照（不是增量），方便完整恢复
- `upper_refs`：例如 `{0: "spec_v1", 1: "ontology_v3", 2: "concepts_v5"}` 表示这次 Layer 3 的 commit 是建立在那些上层版本之上的

### 2.3 树的存储

`project/.konceptos/dag.json`：

```json
{
  "version": "4.0",
  "current": "commit_a3f9b2c8",
  "commits": {
    "commit_root": {
      "id": "commit_root",
      "parent": null,
      "layer": 0,
      "timestamp": 1712486400,
      "description": "initial spec",
      "state": { /* ... */ },
      "upper_refs": {}
    },
    "commit_b1f3a4d5": {
      "id": "commit_b1f3a4d5",
      "parent": "commit_root",
      "layer": 1,
      "timestamp": 1712486500,
      "description": "extracted ontology",
      "state": { /* ontology yaml content */ },
      "upper_refs": { "0": "commit_root" }
    }
  }
}
```

### 2.4 演化操作

```
commit <description>          # 创建新节点（当前 layer 状态的快照）
fork <description>            # 同 commit，但显式表达"这是新分支"
goto <commit_id>              # 跳到任意节点（重建所有 layer 的状态）
undo                          # 跳到当前节点的父亲
log                           # 显示从根到当前的路径
tree                          # 显示整棵树
prune <commit_id>             # 删除一个分支（递归删除其所有后代）
diff <commit_a> <commit_b>    # 显示两个 commit 的差异
```

### 2.5 跳转的语义

`goto <commit_id>` 必须正确恢复**所有五层**的状态。算法：

```python
def goto(target_commit_id):
    target = commits[target_commit_id]
    
    # 1. 恢复目标 commit 自己修改的层
    layer_states[target.layer] = target.state
    
    # 2. 恢复其他层
    for layer_idx in range(5):
        if layer_idx == target.layer:
            continue
        # 从 upper_refs 找到那一层在创建 target 时的状态
        ref_commit_id = target.upper_refs.get(layer_idx)
        if ref_commit_id is None:
            # 这一层在 target 创建时还不存在
            layer_states[layer_idx] = empty_layer_state(layer_idx)
        else:
            # 递归 goto 那个引用 commit
            ref = commits[ref_commit_id]
            layer_states[layer_idx] = ref.state
    
    current = target_commit_id
```

注意 `upper_refs` 只记录上层（不记录下层），所以恢复"未来"的层时它们就是空的。

### 2.6 commit 时的 upper_refs 计算

每次 commit 时，自动记录当前所有 *upper* 层的状态：

```python
def commit(layer_idx, new_state, description):
    # 计算 upper_refs：当前所有上层的最新 commit
    upper_refs = {}
    for upper_layer in range(layer_idx):
        upper_refs[upper_layer] = find_latest_commit_for_layer(upper_layer)
    
    new_commit = Commit(
        id=generate_id(),
        parent=current,
        layer=layer_idx,
        timestamp=time.time(),
        description=description,
        state=new_state,
        upper_refs=upper_refs
    )
    commits[new_commit.id] = new_commit
    current = new_commit.id
```

---

## 第 3 部分 — Phase 工作流

v4 把整个流程切成五个 phase。每个 phase 自动跑完后暂停，等待用户确认。

### 3.1 Phase 概览

| Phase | 输入 | 输出 | LLM 上下文 | 自动/手动 |
|-------|------|------|-----------|----------|
| 1 | spec/ | ontology.yaml | spec 全文 | LLM 主导 |
| 2 | ontology.yaml | concepts.yaml + laws/*.py | ontology + spec 段落 | LLM 主导，人审核 |
| 3 | concepts.yaml | ports.yaml + modules.yaml | concepts + ontology | LLM 主导 |
| 4 | modules.yaml | modules/*.js | 单个模块的概念 + 端口 | LLM 主导，每个模块独立 |
| 5 | modules/*.js + framework/ | output/main.html (或其他平台) | 不调用 LLM | 纯机械组装 |

每个 phase 完成后：
1. 自动 commit 到对应 layer 的 DAG
2. 显示 phase 总结
3. 暂停，等待用户输入：`[c]ontinue / [e]dit / [r]egenerate`

### 3.2 Phase 1: Spec → Ontology

**输入**：`project/spec/*.md`

**LLM Prompt 模板**：

```
You are an ontology extractor. Read the specification below and extract a list 
of domain symbols.

A domain symbol represents a stable named concept in the domain. Examples:
  $FIRE_PLAYER, $WATER_TILE, $RED_GEM, $EXIT_DOOR

Rules for symbols:
1. Use $UPPER_SNAKE_CASE
2. Each symbol represents ONE thing in the domain
3. Provide a 2-5 sentence description that may reference other symbols
4. Provide a spec_anchor pointing to the relevant location in the spec
5. Extract symbols for both nouns (entities) and key parameters (constants like 
   $GRAVITY, $MOVE_SPEED)
6. Don't extract code-level details (function names, variable names)

Output ONLY a YAML document with this structure:
  symbols:
    $SYMBOL_NAME:
      description: "..."
      spec_anchor: "spec/main.md#section_name:paragraph_idx"

--- SPECIFICATION ---
{spec_content}
--- END SPECIFICATION ---
```

**Phase 1 总结输出格式**：

```
[Phase 1 complete]
  Generated 14 ontology symbols:
    $FIRE_PLAYER       (anchor: spec/main.md#玩家角色:1)
    $WATER_PLAYER      (anchor: spec/main.md#玩家角色:2)
    $LAVA_TILE         (anchor: spec/main.md#关卡元素:2)
    ...
  
  Coverage check:
    ✓ All non-trivial nouns in spec extracted
    ⚠ 2 symbols have no spec_anchor
  
  Press [c] to continue to Phase 2
  Press [e] to edit ontology.yaml
  Press [r] to regenerate this phase
```

### 3.3 Phase 2: Ontology → Concepts + Laws

**输入**：`project/ontology.yaml` + `project/spec/`

**LLM Prompt 模板**：

```
You are a software architect. Given a domain ontology and the original 
specification, design a concept lattice that captures the system's structure.

A concept groups together ontology symbols that should be considered as one
"unit of capability". Each concept carries laws — rules that must be true on
its symbols.

Rules:
1. Concepts are FUNCTIONAL groupings, NOT entity groupings.
   WRONG: C_fire_player, C_water_player, C_lava_pool
   RIGHT: C_player_dynamics, C_player_hazard, C_collectibles
   
2. Each concept has 1-5 laws. If you have more, split the concept.

3. Each law has:
   - id: snake_case identifier
   - statement: human-readable, can reference $ONTOLOGY_SYMBOLS
   - formal: pseudo-mathematical expression
   - check_pseudocode: Python-like pseudo-code that could become a check function
   - spec_anchor: where in the spec this law comes from

4. Concepts can have a partial order via parent_concepts/child_concepts.
   A child concept inherits its parent's laws.

5. Cover the entire ontology — every symbol should be in at least one concept's intent.

6. Cover the entire spec — every important rule in the spec should map to at least one law.

Output YAML:
  concepts:
    C_<name>:
      intent: [$SYMBOL_1, $SYMBOL_2, ...]
      laws:
        - id: ...
          statement: "..."
          formal: |
            ...
          check_pseudocode: |
            ...
          spec_anchor: "..."
      design_rationale: "..."
      parent_concepts: []
      child_concepts: []

--- ONTOLOGY ---
{ontology_yaml}

--- SPEC ---
{spec_content}
```

LLM 输出后，引擎对每条 law 单独再次调用 LLM 生成 check 函数：

```
You are writing a Python check function for a law in a software specification system.

The law is:
  id: {law_id}
  statement: {law_statement}
  formal: {law_formal}
  check_pseudocode: {check_pseudocode}

The function must:
1. Be named `check`
2. Accept a single `state` dict argument
3. Return a list of violation strings (empty if law holds)
4. Use a SYMBOLS dict at the top of the file to reference ontology symbols
5. NOT contain any string literals like '$FIRE_PLAYER' — always use SYMBOLS['FIRE_PLAYER']

Available ontology symbols:
{ontology_symbols_list}

Expected state structure:
  state['players']: dict[player_id, {type: $SYMBOL, position: {row, col}, alive: bool, ...}]
  state['terrain']: 2D list of $SYMBOL strings
  ... (extend based on law requirements)

Output ONLY the Python file contents. No markdown fences.
```

最后引擎生成 positive_example 和 negative_example 文件，跑 check 验证它们的正确性。

**Phase 2 总结输出**：

```
[Phase 2 complete]
  Generated 6 concepts with 18 laws total
  
  Concept coverage:
    C_player_dynamics       4 laws
    C_player_hazard         3 laws
    C_collectibles          2 laws
    C_level_progression     4 laws
    C_interactives          3 laws
    C_visualization         2 laws
  
  Symbol coverage:
    ✓ All 14 ontology symbols referenced
  
  Spec coverage:
    ⚠ 2 spec sections have no covering law:
      - spec/main.md#过关条件:2 (perfect clear condition)
      - spec/main.md#物理参数:3 (max jump height)
  
  Law check function validation:
    ✓ 16 laws pass positive/negative example tests
    ✗ 2 laws fail their own examples — these are marked buggy
  
  Press [c] to continue (will fix buggy laws first)
  Press [e] to edit concepts/laws
  Press [r] to regenerate phase 2
```

### 3.4 Phase 3: Concepts → Modules + Ports

**输入**：`concepts.yaml` + `ontology.yaml`

**LLM Prompt 模板**：

```
You are a software architect. Given a concept lattice, design:
1. A set of modules, each implementing 1-3 concepts
2. The data ports needed (auto-derived from concept intents)

Module rules:
1. Each module has init(inputs) and update(inputs, controls, dt) methods
2. A module implements 1-3 concepts (more = too big, split it)
3. Modules connect via typed ports — no string channel names
4. Every concept must be implemented by exactly one module (no orphans, no duplicates)
5. Modules should be functionally cohesive

Port derivation:
- For each ontology symbol referenced in ANY concept's intent, generate a port
- The port's semantic_tag is the symbol
- The port's type is inferred from the symbol's description and how it's used
- The port id is the content hash of (semantic_tag + type)

Output YAML:
  modules:
    <ModuleName>:
      implements_concepts: [C_xxx, C_yyy]
      inputs: [$SYMBOL_1, $SYMBOL_2]
      outputs: [$SYMBOL_3]
  
  ports:
    - semantic_tag: $SYMBOL_1
      type: { kind: ..., ... }

--- CONCEPTS ---
{concepts_yaml}

--- ONTOLOGY ---
{ontology_yaml}
```

引擎接收 LLM 输出后，自动计算每个 port 的内容哈希作为 ID。

**Phase 3 总结**：

```
[Phase 3 complete]
  Generated 7 modules using 12 ports
  
  Modules:
    LevelGenerator       implements C_level_progression
    PhysicsEngine        implements C_player_dynamics, C_collision_resolution
    PlayerController     implements C_player_dynamics
    HazardManager        implements C_player_hazard
    GemManager           implements C_collectibles
    InteractionManager   implements C_interactives
    Renderer             implements C_visualization
  
  Concept coverage:
    ✓ All 6 concepts implemented
  
  Module law dependency order:
    1. LevelGenerator    (no deps — can run first)
    2. PlayerController  (depends on LevelGenerator's $PLAYER_DYNAMICS)
    3. PhysicsEngine     (depends on PlayerController's velocities)
    4. HazardManager     (depends on PhysicsEngine's positions)
    5. GemManager        (depends on PhysicsEngine's positions)
    6. InteractionManager (depends on PhysicsEngine's positions)
    7. Renderer          (depends on all above)
  
  Press [c] to continue to Phase 4 (impl all modules in order)
  Press [e] to edit modules.yaml or ports.yaml
  Press [r] to regenerate phase 3
```

### 3.5 Phase 4: Implementation

按 law 依赖顺序逐个生成模块代码。

**单模块 LLM Prompt**：

```
You are writing a JavaScript module for the KonceptOS runtime.

Module: {module_name}
Implements concepts: {concept_ids}

Inputs (positional):
  inputs[0]: {semantic_tag_0}
    type: {type_0_pretty_print}
  inputs[1]: {semantic_tag_1}
    type: {type_1_pretty_print}
  ...

Outputs (positional):
  Output index 0: {semantic_tag_out_0}
    type: {type_out_0_pretty_print}
  ...

Laws this module must satisfy:
{for each concept, for each law:}
  Law: {law_id}
    Statement: {statement}
    Formal: {formal}
    
Design rationale:
{concept design rationales}

CRITICAL RULES:
1. Use ONLY positional inputs[i]. Do NOT use any string channel names.
2. Do NOT call state.read() or state.write() — there is no global state.
3. Do NOT use addEventListener or any DOM API. All input comes via the 
   `controls` parameter to update(inputs, controls, dt).
4. All ontology symbols ($FIRE_PLAYER etc) appear as STRING VALUES inside data
   structures, not as identifiers. Reference them as the literal string e.g.
   `if (player.type === '$FIRE_PLAYER')`.
5. The module returns from init/update an object like { 0: outputValue0, 1: outputValue1 }
   where keys are output indices.
6. The module must satisfy ALL listed laws when its output is checked.

Output ONLY the JavaScript file content, including the comment header. No 
markdown fences.
```

代码生成完毕后，立即执行验证：

```python
def verify_module(module_name):
    code = read_module_code(module_name)
    
    # 1. 静态检查
    static_issues = []
    if 'state.read(' in code or 'state.write(' in code:
        static_issues.append("uses forbidden state.read/write")
    if 'addEventListener' in code:
        static_issues.append("uses forbidden addEventListener")
    if 'document.createElement' in code:
        static_issues.append("uses forbidden createElement")
    if not re.search(r'\binit\s*\(\s*inputs\s*\)', code):
        static_issues.append("missing init(inputs) method")
    if not re.search(r'\bupdate\s*\(\s*inputs\s*,\s*controls\s*,\s*dt\s*\)', code):
        static_issues.append("missing update(inputs, controls, dt) method")
    
    if static_issues:
        return reject(module_name, static_issues)
    
    # 2. 在 sandboxed JS 环境中加载模块
    sandbox = create_js_sandbox()
    sandbox.load(code)
    
    # 3. 跑 init + 一次 update（用每个 law 的 positive_example 作为初始 state）
    module = sandbox.get_default_export()
    
    # 4. 对每条相关 law 跑 check
    for concept_id in module.implements_concepts:
        concept = concepts[concept_id]
        for law in concept.laws:
            if law.deprecated:
                continue
            
            # 用 positive_example 作为输入
            initial_state = load_json(law.positive_example)
            
            # 把 initial_state 转换为 module 的输入格式
            inputs = build_inputs_for_module(module_name, initial_state)
            
            # 跑 init
            result_init = sandbox.call(module.init, [inputs])
            
            # 跑 update
            result_update = sandbox.call(module.update, [inputs, {}, 1.0])
            
            # 把 module 的输出和 input 组合成完整的 state
            new_state = merge_outputs_into_state(initial_state, result_update, module_name)
            
            # 跑 law check
            check_fn = load_check_function(law.check_file)
            violations = check_fn(new_state)
            
            if violations:
                return reject(module_name, law, violations)
    
    return accept(module_name)
```

**Law 违反时的处理**：

```
Law violation in PhysicsEngine:
  Law: gravity_applied
  Concept: C_player_dynamics
  Statement: "Players' vy increases by $GRAVITY each frame when not grounded"
  
  Violations:
    - p1 vy unchanged after update (was 0, still 0)
  
  Module code (preview):
    update(inputs, controls, dt) {
      const players = inputs[0];
      // ... no gravity application ...
    }
  
  Options:
    [r] Regenerate module with violation feedback
    [e] Manually edit modules/PhysicsEngine.js
    [s] Show full module code
    [l] Show law details
    [b] Mark law as buggy and skip
    [a] Abort phase 4
  
  Choice:
```

如果选 `r`，引擎重新调用 LLM，prompt 中加入违反详情：

```
PREVIOUS ATTEMPT FAILED LAW CHECK:
  Law: gravity_applied
  Statement: "Players' vy increases by $GRAVITY each frame when not grounded"
  Violations:
    - p1 vy unchanged after update (was 0, still 0)
  
  Your code:
  {previous_code}
  
  Fix the code so it passes this law. Output the COMPLETE corrected file.
```

### 3.6 Phase 5: Assembly

**输入**：`modules/*.js` + `framework/`

**framework/ 目录内容**：

```
framework/
  framework.js          # 运行时（不依赖 KonceptOS，是目标平台的代码）
  assemble_template.html # HTML 模板，含 <!--MODULES-->、<!--LOOP--> 等占位符
  config.yaml           # 平台配置
```

framework.js 内容示例（HTML+Canvas 平台）：

```javascript
// KonceptOS framework v4 — HTML+Canvas runtime
// This is loaded by assemble_template.html. It provides:
//  - The render context (canvas + ctx)
//  - The controls object (keyboard input)
//  - The wiring engine (connects modules by semantic_tag)

const Konceptos = {
  modules: [],   // populated by assembly
  ports: {},     // populated by assembly: semantic_tag -> current value
  
  registerModule(name, mod, inputs, outputs) {
    this.modules.push({ name, mod, inputs, outputs });
  },
  
  init() {
    for (const m of this.modules) {
      const inputArr = m.inputs.map(tag => this.ports[tag]);
      const result = m.mod.init(inputArr);
      for (let i = 0; i < m.outputs.length; i++) {
        this.ports[m.outputs[i]] = result[i];
      }
    }
  },
  
  update(controls, dt) {
    for (const m of this.modules) {
      const inputArr = m.inputs.map(tag => this.ports[tag]);
      try {
        const result = m.mod.update(inputArr, controls, dt);
        for (let i = 0; i < m.outputs.length; i++) {
          this.ports[m.outputs[i]] = result[i];
        }
      } catch (e) {
        console.error(`Module ${m.name} update failed:`, e);
      }
    }
  }
};
```

assemble_template.html：

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>KonceptOS App</title>
  <style>
    body { margin: 0; background: #000; display: flex; justify-content: center; align-items: center; height: 100vh; }
    canvas { border: 1px solid #333; }
  </style>
</head>
<body>
  <canvas id="canvas"></canvas>
  <script>
    <!--FRAMEWORK-->
    
    <!--MODULES-->
    
    // Wire modules
    <!--WIRING-->
    
    // Set up controls
    const controls = { keys: {} };
    document.addEventListener('keydown', e => { controls.keys[e.code] = true; });
    document.addEventListener('keyup', e => { controls.keys[e.code] = false; });
    
    // Initialize and start loop
    Konceptos.init();
    let lastTime = performance.now();
    function loop(now) {
      const dt = (now - lastTime) / 1000;
      lastTime = now;
      Konceptos.update(controls, dt);
      requestAnimationFrame(loop);
    }
    requestAnimationFrame(loop);
  </script>
</body>
</html>
```

**Assemble 算法**：

```python
def assemble(output_path='output/main.html'):
    template = read_file('framework/assemble_template.html')
    framework_js = read_file('framework/framework.js')
    
    # 1. 按 law 依赖顺序排序模块
    order = topological_sort_modules()
    
    # 2. 拼接所有模块代码
    modules_js = []
    wiring_js = []
    for module_name in order:
        mod = modules[module_name]
        code = read_file(mod.code_file)
        # 包装成命名导出
        modules_js.append(f"const __mod_{module_name} = (function() {{ {code} return arguments[0]; }})({{}});")
        # 注册到 Konceptos
        inputs_json = json.dumps(mod.inputs)
        outputs_json = json.dumps(mod.outputs)
        wiring_js.append(
            f"Konceptos.registerModule('{module_name}', __mod_{module_name}.default, {inputs_json}, {outputs_json});"
        )
    
    # 3. 替换占位符
    output = template
    output = output.replace('<!--FRAMEWORK-->', framework_js)
    output = output.replace('<!--MODULES-->', '\n'.join(modules_js))
    output = output.replace('<!--WIRING-->', '\n'.join(wiring_js))
    
    # 4. 写文件
    write_file(output_path, output)
    print(f"Assembled → {output_path}")
```

---

## 第 4 部分 — 文件结构

### 4.1 项目目录

```
my_project/
  spec/
    main.md
    physics.md
  
  ontology.yaml
  
  concepts.yaml
  laws/
    fire_dies_in_water.py
    water_dies_in_lava.py
    poison_kills_both.py
    ...
  examples/
    fire_dies_in_water_pos.json
    fire_dies_in_water_neg.json
    ...
  
  ports.yaml
  
  modules.yaml
  modules/
    LevelGenerator.js
    PhysicsEngine.js
    ...
  
  framework/              # 目标平台的运行时（用户提供或从模板复制）
    framework.js
    assemble_template.html
    config.yaml
  
  output/                 # phase 5 的产物
    main.html
  
  .konceptos/
    dag.json              # 演化历史
    config.yaml           # 项目配置
    cache/                # LLM 调用缓存（可选）
```

### 4.2 KonceptOS 源码结构

```
konceptos_v4/
  __init__.py
  __main__.py            # 入口
  
  cli.py                 # 命令行解析 + REPL
  
  layers/
    __init__.py
    layer0_spec.py       # spec 加载、anchor 解析
    layer1_ontology.py   # ontology.yaml 读写、验证
    layer2_concepts.py   # concepts.yaml 读写、laws 加载
    layer3_ports.py      # ports.yaml 读写、type 哈希
    layer4_modules.py    # modules.yaml + 模块代码读写
  
  phases/
    __init__.py
    phase1_extract_ontology.py
    phase2_design_concepts.py
    phase3_design_modules.py
    phase4_impl_modules.py
    phase5_assemble.py
  
  evolution/
    __init__.py
    tree.py              # Commit、tree 操作
    storage.py           # dag.json 读写
  
  verify/
    __init__.py
    static_check.py      # 模块代码静态检查
    law_runner.py        # 加载和执行 check 函数
    js_sandbox.py        # JavaScript 沙箱（用 PyExecJS 或 quickjs）
  
  llm/
    __init__.py
    client.py            # OpenRouter API 客户端
    prompts.py           # prompt 模板
  
  util/
    __init__.py
    yaml_io.py           # YAML 读写（保留注释）
    hashing.py           # 内容哈希
    colors.py            # 终端颜色
    json_extract.py      # 从 LLM 输出提取 JSON
  
  templates/             # 内置项目模板
    canvas2d/
      framework.js
      assemble_template.html
      config.yaml
```

### 4.3 主要 Python 模块的职责

#### `__main__.py`

```python
"""KonceptOS v4 entry point."""
import sys
from .cli import main

if __name__ == '__main__':
    sys.exit(main())
```

#### `cli.py`

入口分发。处理两种模式：
1. **命令模式**：`konceptos extract-ontology`、`konceptos impl PhysicsEngine` 等单次命令
2. **REPL 模式**：`konceptos repl` 进入交互式

REPL 命令调度到对应的 phase 模块或 layer 模块。

#### `layers/layer1_ontology.py`

```python
class OntologyLayer:
    def __init__(self, project_root: str):
        self.path = Path(project_root) / "ontology.yaml"
        self.symbols: dict[str, dict] = {}
        self.frozen: bool = False
        self.load()
    
    def load(self): ...
    def save(self): ...
    def add(self, symbol: str, description: str, spec_anchor: str): ...
    def deprecate(self, symbol: str, reason: str): ...
    def freeze(self): ...
    def get_active_symbols(self) -> list[str]: ...
    def validate(self) -> list[str]:
        """Returns list of validation errors."""
```

每一层都有类似的 Layer 类。它们的职责：
- 加载/保存这一层的 yaml 文件
- 提供修改 API
- 提供验证 API

#### `phases/phase1_extract_ontology.py`

```python
def run_phase1(project_root: str, llm_client) -> dict:
    """
    Read all spec files, call LLM to extract ontology, write ontology.yaml.
    Return summary dict for display.
    """
    spec_content = read_all_specs(project_root)
    prompt = render_phase1_prompt(spec_content)
    response = llm_client.ask(prompt)
    ontology_data = parse_yaml_from_response(response)
    
    layer1 = OntologyLayer(project_root)
    for symbol, info in ontology_data['symbols'].items():
        layer1.add(symbol, info['description'], info['spec_anchor'])
    layer1.save()
    
    # Commit to tree
    tree = TreeStorage(project_root)
    commit_id = tree.commit(layer=1, state=layer1.serialize(), 
                            description="Phase 1: extracted ontology")
    
    return {
        'symbols_count': len(layer1.symbols),
        'commit_id': commit_id,
        'warnings': layer1.validate(),
    }
```

类似地实现 phase2-5。

#### `verify/js_sandbox.py`

最关键的实现细节之一。用 Python 库执行 JavaScript 代码。推荐方案：

**方案 A：PyMiniRacer**（基于 V8）
```python
from py_mini_racer import MiniRacer

class JSSandbox:
    def __init__(self):
        self.ctx = MiniRacer()
    
    def load_module(self, code: str) -> str:
        # 把 ES module 转成可调用的形式
        wrapped = f"""
        var __module = (function() {{
            var module = {{ exports: {{}} }};
            var exports = module.exports;
            {code.replace('export default', 'module.exports.default =')}
            return module.exports;
        }})();
        """
        self.ctx.eval(wrapped)
        return "__module"
    
    def call(self, module_var: str, method: str, args: list) -> any:
        args_json = json.dumps(args)
        return self.ctx.eval(f"{module_var}.default.{method}.apply(null, {args_json})")
```

**方案 B：quickjs**
```python
import quickjs

class JSSandbox:
    def __init__(self):
        self.ctx = quickjs.Context()
    # ...
```

实现选其中一个。安装命令：`pip install py-mini-racer` 或 `pip install quickjs`。

#### `verify/law_runner.py`

```python
class LawRunner:
    def __init__(self, project_root: str, ontology: OntologyLayer):
        self.project_root = project_root
        self.ontology = ontology
    
    def load_check_function(self, check_file_path: str):
        """Dynamically load a Python file and return its `check` function."""
        full_path = Path(self.project_root) / check_file_path
        spec = importlib.util.spec_from_file_location("law_check", full_path)
        module = importlib.util.module_from_spec(spec)
        spec.loader.exec_module(module)
        
        # Validate SYMBOLS dict
        if not hasattr(module, 'SYMBOLS'):
            raise ValueError(f"{check_file_path}: missing SYMBOLS dict")
        for key, value in module.SYMBOLS.items():
            if value not in self.ontology.symbols:
                raise ValueError(
                    f"{check_file_path}: SYMBOLS[{key}] = {value} "
                    f"references unknown ontology symbol"
                )
        
        return module.check
    
    def validate_law(self, law: dict) -> list[str]:
        """Run check on positive and negative examples. Returns errors."""
        check_fn = self.load_check_function(law['check_file'])
        
        errors = []
        pos = json.load(open(Path(self.project_root) / law['positive_example']))
        violations = check_fn(pos['state'])
        if violations:
            errors.append(f"positive example failed: {violations}")
        
        neg = json.load(open(Path(self.project_root) / law['negative_example']))
        violations = check_fn(neg['state'])
        if not violations:
            errors.append("negative example was not flagged")
        
        return errors
```

---

## 第 5 部分 — 命令行接口

### 5.1 一次性命令

```
konceptos init <project_dir> [--template canvas2d]
    Create a new project directory with skeleton files.

konceptos extract-ontology
    Run Phase 1: extract ontology from spec/.

konceptos design-concepts
    Run Phase 2: design concepts and laws.

konceptos design-modules
    Run Phase 3: design modules and ports.

konceptos impl [<module_name>]
    Run Phase 4. With argument: impl one module. Without: impl all in order.

konceptos verify [--module <name>] [--law <id>]
    Run verification. Without filters: verify all modules.

konceptos assemble [--output <path>]
    Run Phase 5: assemble into output/main.html (or specified path).

konceptos auto
    Run all 5 phases sequentially. Stops on errors.

konceptos repl
    Enter interactive REPL.
```

### 5.2 REPL 命令

```
# View
ontology                  show all ontology symbols
ontology <symbol>         show one symbol's details
concepts                  show all concepts
concept <id>              show one concept and its laws
ports                     show all ports
port <id_or_tag>          show one port
modules                   show all modules
module <name>             show one module
law <id>                  show one law (statement, formal, code, examples)

# Edit
ontology add <symbol> <description>
ontology deprecate <symbol> <reason>
ontology freeze

concept add <id>          (interactive)
law add <concept_id>      (interactive)
law deprecate <id>

port add <semantic_tag> <type_yaml>
module add <name> <implements_concepts>

# Phase
phase1 / extract-ontology
phase2 / design-concepts
phase3 / design-modules
phase4 / impl
phase5 / assemble

impl <module>             impl one module
verify [<module>]         verify
auto                      run all phases

# Tree
commit <description>      commit current state
fork <description>        explicit fork
goto <commit_id>          jump to a commit
undo                      jump to parent
log                       show path from root to current
tree                      show full tree
prune <commit_id>         delete a branch
diff <a> <b>              diff two commits

# LLM debugging
llm last                  show last LLM response
llm prompt                show last LLM prompt
llm regenerate            re-run last LLM call

# Files
save                      save all layers to disk
load                      reload all layers from disk
status                    show what's modified, what needs commit

# Help
help                      show all commands
help <command>            show command details
quit                      exit REPL
```

### 5.3 命令实现要点

每个命令对应一个 `cmd_*` 函数：

```python
def cmd_ontology(args):
    if not args:
        print_ontology_table()
    elif args[0] == 'add':
        ontology_layer.add(args[1], ' '.join(args[2:]), spec_anchor='?')
    elif args[0] == 'deprecate':
        ontology_layer.deprecate(args[1], ' '.join(args[2:]))
    elif args[0] == 'freeze':
        ontology_layer.freeze()
    else:
        # Treat as symbol name
        print_ontology_symbol(args[0])
```

---

## 第 6 部分 — 实现里程碑

不要试图一次实现完整的 v4。分四个里程碑，每个完成后都有可用产物。

### 6.1 M1: Ontology 层（1-2 周）

**目标**：只加 Layer 0 + Layer 1。其他流程保持类似 v3。

**交付物**：
- `layers/layer0_spec.py`
- `layers/layer1_ontology.py`
- `phases/phase1_extract_ontology.py`
- `cli.py` 支持 `extract-ontology`、`ontology show/add/deprecate/freeze`
- 模块代码可以引用 ontology 符号（用字符串），但还没有 ports
- 简单的 tree 结构（只有 Layer 0 和 Layer 1 的节点）

**验证标准**：
- 跑 `konceptos init my_test`，创建项目
- 写一个简单 spec，跑 `extract-ontology`，得到 ontology.yaml
- 跑 `ontology show`，看到所有符号
- 重命名一个符号（deprecate + 新增），ontology.yaml 正确更新

**价值**：验证"引入 ontology 间接层"是否真的能解决命名问题。

### 6.2 M2: Concept Laws（2-3 周）

**目标**：加 Layer 2 的概念和 laws。但 laws 暂时只有 statement，不可执行。

**交付物**：
- `layers/layer2_concepts.py`
- `phases/phase2_design_concepts.py`
- 概念格的偏序关系 + 继承
- 概念和 ontology 符号的关联
- `cli.py` 支持 `concepts show`、`concept show <id>`、`law show <id>`

**验证标准**：
- 在 M1 的项目上跑 `design-concepts`
- 得到 concepts.yaml，每个概念有 1-5 条 laws（statement 形式）
- 修改一个概念，commit，goto 之前的版本能正确恢复

**价值**：信息有了不依附于对象的家。

### 6.3 M3: 可执行 Laws（3-4 周）

**目标**：给 laws 加 check 函数。impl 后自动跑。

**交付物**：
- `verify/law_runner.py`
- `verify/js_sandbox.py`
- LLM 自动生成 check 函数 + positive/negative example
- Law 自验证（用例 → check 函数的 sanity check）
- impl 时自动跑相关 laws，违反时拒绝

**验证标准**：
- 在 M2 的项目上跑 `design-concepts`，每条 law 自动得到 check 函数和示例
- 故意写一个错误的模块代码，verify 能检测到 law 违反并报告

**价值**：信息守恒从"人审"变成"机器查"。

### 6.4 M4: 类型化端口 + 完整流程（4-6 周）

**目标**：加 Layer 3 + Layer 4 的完整重构。Phase 化流程完整。

**交付物**：
- `layers/layer3_ports.py` — 端口类型系统、内容哈希
- `layers/layer4_modules.py` — 模块代码 + 元数据
- `phases/phase3_design_modules.py`
- `phases/phase4_impl_modules.py`
- `phases/phase5_assemble.py`
- 完整的 `auto` 命令
- 完整的树形 DAG

**验证标准**：
跑通完整的森林冰火人项目：
```
konceptos init fireboy --template canvas2d
# 把 spec 放进 spec/main.md
konceptos auto
# 一路自动跑完，遇到 law violation 时人介入
# 最终得到 output/main.html，浏览器打开能玩
```

总计：3-4 个月，每个 milestone 完成后都有可用产物。

---

## 第 7 部分 — 关键算法

### 7.1 内容哈希（端口 ID）

```python
import hashlib
import json

def compute_port_id(semantic_tag: str, type_def: dict) -> str:
    """
    Compute content hash for a port.
    The hash depends ONLY on semantic_tag + type_def, not on aliases or other metadata.
    """
    canonical = json.dumps(
        {"tag": semantic_tag, "type": type_def},
        sort_keys=True,
        separators=(',', ':'),
        ensure_ascii=False,
    )
    h = hashlib.sha256(canonical.encode('utf-8')).hexdigest()
    return f"port_{h[:8]}"
```

### 7.2 模块的 law 依赖排序

```python
def topological_sort_modules(modules: dict, concepts: dict) -> list[str]:
    """
    Sort modules so that if module B's laws depend on module A's outputs,
    A comes before B.
    """
    # 1. Build dep graph: for each module, what symbols does it READ?
    deps = {}  # module_name -> set of input semantic_tags
    produces = {}  # semantic_tag -> module_name (writers)
    
    for name, mod in modules.items():
        deps[name] = set(mod['inputs'])
        for tag in mod['outputs']:
            if tag in produces:
                raise ValueError(f"Multiple writers for {tag}: {produces[tag]} and {name}")
            produces[tag] = name
    
    # 2. Build edge list: A -> B if B reads what A writes
    edges = {}   # module_name -> list of dependents
    in_degree = {name: 0 for name in modules}
    for name in modules:
        edges[name] = []
    
    for name, input_tags in deps.items():
        for tag in input_tags:
            writer = produces.get(tag)
            if writer is None:
                continue  # external input
            if writer == name:
                continue  # self-loop (RW), allowed
            edges[writer].append(name)
            in_degree[name] += 1
    
    # 3. Kahn's algorithm
    queue = [n for n, d in in_degree.items() if d == 0]
    result = []
    while queue:
        n = queue.pop(0)
        result.append(n)
        for m in edges[n]:
            in_degree[m] -= 1
            if in_degree[m] == 0:
                queue.append(m)
    
    if len(result) != len(modules):
        # Cycle detected
        remaining = set(modules) - set(result)
        raise ValueError(f"Module dependency cycle involving: {remaining}")
    
    return result
```

### 7.3 跳转算法（goto）

```python
def goto(target_id: str, tree: dict, layer_states: dict):
    target = tree['commits'][target_id]
    
    # Reset all layers
    for layer in range(5):
        layer_states[layer] = empty_state(layer)
    
    # Restore the target layer
    layer_states[target.layer] = deepcopy(target.state)
    
    # Restore upper layers from upper_refs
    for upper_layer, ref_id in target.upper_refs.items():
        ref = tree['commits'][ref_id]
        # Recursively get the state — but actually, since each commit has the full state,
        # just copy it directly
        layer_states[upper_layer] = deepcopy(ref.state)
        # Also restore THAT commit's upper refs (transitively)
        for k, v in ref.upper_refs.items():
            if k not in target.upper_refs:
                # Already covered by target's chain
                continue
    
    # NOTE: lower layers (below target.layer) are NOT restored
    # Those are "future" relative to this commit
    
    tree['current'] = target_id
```

### 7.4 LLM 输出 YAML 提取

```python
def extract_yaml_from_response(text: str) -> dict:
    """
    LLM responses sometimes wrap YAML in markdown fences or include preamble.
    Extract the YAML block.
    """
    import yaml
    
    # Strip markdown fences
    text = re.sub(r'```(?:yaml|yml)?\n?', '', text)
    text = re.sub(r'```\s*$', '', text)
    
    # Strip leading "Here is the YAML:" type preamble
    # Find the first line that looks like YAML
    lines = text.split('\n')
    start = 0
    for i, line in enumerate(lines):
        stripped = line.strip()
        if stripped and not stripped.startswith('#'):
            if ':' in stripped and not stripped.endswith(':'):
                start = i
                break
            elif stripped.endswith(':'):
                start = i
                break
    
    yaml_text = '\n'.join(lines[start:])
    
    try:
        return yaml.safe_load(yaml_text)
    except yaml.YAMLError as e:
        raise ValueError(f"Failed to parse LLM output as YAML: {e}\n\nRaw output:\n{text}")
```

### 7.5 静态检查模块代码

```python
FORBIDDEN_PATTERNS = [
    (r"state\.read\s*\(", "uses state.read (use positional inputs[i] instead)"),
    (r"state\.write\s*\(", "uses state.write (return outputs from update())"),
    (r"state\.merge\s*\(", "uses state.merge (return outputs from update())"),
    (r"addEventListener\s*\(", "uses addEventListener (use controls parameter)"),
    (r"document\.createElement", "uses document.createElement (canvas is provided by framework)"),
    (r"document\.getElementById", "uses document.getElementById (canvas is provided by framework)"),
    (r"\bwindow\.", "uses window object (sandboxed)"),
]

REQUIRED_PATTERNS = [
    (r"\binit\s*\(\s*inputs\s*\)", "missing init(inputs) method"),
    (r"\bupdate\s*\(\s*inputs\s*,\s*controls\s*,\s*dt\s*\)", 
     "missing update(inputs, controls, dt) method"),
    (r"\bexport\s+default\b", "missing 'export default' statement"),
]

def static_check_module(code: str) -> list[str]:
    issues = []
    
    for pattern, msg in FORBIDDEN_PATTERNS:
        if re.search(pattern, code):
            issues.append(f"FORBIDDEN: {msg}")
    
    for pattern, msg in REQUIRED_PATTERNS:
        if not re.search(pattern, code):
            issues.append(f"REQUIRED: {msg}")
    
    # Brace balance
    if code.count('{') != code.count('}'):
        issues.append(f"brace mismatch: {code.count('{')} open, {code.count('}')} close")
    
    return issues
```

---

## 第 8 部分 — Python 依赖

```
# requirements.txt

# YAML I/O
ruamel.yaml>=0.17.0      # preserves comments and ordering

# JavaScript sandbox (choose ONE)
py-mini-racer>=0.6.0     # V8-based, recommended
# OR
# quickjs>=1.19.0        # smaller, simpler

# LLM API
requests>=2.28.0

# Misc
colorama>=0.4.4          # Windows terminal colors
python-dotenv>=0.19.0    # for OPENROUTER_API_KEY
```

`pyproject.toml`：

```toml
[project]
name = "konceptos"
version = "4.0.0"
requires-python = ">=3.9"
dependencies = [
    "ruamel.yaml>=0.17.0",
    "py-mini-racer>=0.6.0",
    "requests>=2.28.0",
    "colorama>=0.4.4",
    "python-dotenv>=0.19.0",
]

[project.scripts]
konceptos = "konceptos_v4.cli:main"
```

---

## 第 9 部分 — 配置和环境

### 9.1 项目配置

`project/.konceptos/config.yaml`：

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
  phase1:
    auto_continue: false   # if true, skip [c]ontinue prompt
  phase2:
    auto_continue: false
  phase3:
    auto_continue: false
  phase4:
    auto_continue: true    # impl is more automatable
    max_retries_per_module: 3
  phase5:
    auto_continue: true

verification:
  strict_static_check: true
  strict_law_check: true
```

### 9.2 全局配置

`~/.konceptos/config.yaml`：

```yaml
default_template: canvas2d
default_model: anthropic/claude-opus-4-6
```

### 9.3 环境变量

```
OPENROUTER_API_KEY      Required: API key for LLM
OPENROUTER_MODEL        Optional: override model (default from config)
KONCEPTOS_PROJECT       Optional: default project path
KONCEPTOS_NO_COLOR      Optional: disable terminal colors
```

---

## 第 10 部分 — 已知陷阱与应对

实现过程中容易踩的坑，提前列出。

### 10.1 LLM 截断

**症状**：LLM 返回的 YAML 不完整，最后一个概念半截。

**应对**：
- 默认 max_tokens=128000（Opus 的上限）
- 检查 finish_reason，如果是 length 立刻 warn
- 不要自动续写——v3 试过，效果差。让用户看到截断后手动 retry

### 10.2 LLM 不遵守格式

**症状**：LLM 输出包含 markdown 围栏、preamble、解释文字。

**应对**：
- prompt 最后加 "Output ONLY the YAML. No markdown fences. No explanation."
- 解析时容错：剥离围栏、跳过 preamble
- 如果连续 2 次解析失败，停下让用户看 raw output

### 10.3 命名漂移在 Layer 4 卷土重来

**症状**：模块代码里出现 `state.read('player_positions')`——LLM 忘了规则。

**应对**：
- prompt 里反复强调"NO string channel names"
- 静态检查无情拒绝
- 如果重试 3 次都失败，停下让人介入

### 10.4 ontology 符号在 check 函数里被硬编码

**症状**：check 函数写成 `if player.type == '$FIRE_PLAYER'` 而不是 `SYMBOLS['FIRE_PLAYER']`。

**应对**：
- check 函数 LLM 的 prompt 强调 SYMBOLS 字典
- 加载 check 函数时，用 AST 解析检测字符串字面量是否包含 `$`
- 如果有，拒绝加载

```python
import ast

def check_no_hardcoded_symbols(file_path: str) -> list[str]:
    with open(file_path) as f:
        tree = ast.parse(f.read())
    
    issues = []
    for node in ast.walk(tree):
        if isinstance(node, ast.Constant) and isinstance(node.value, str):
            if node.value.startswith('$') and len(node.value) > 1:
                issues.append(
                    f"line {node.lineno}: hardcoded symbol literal {node.value!r}, "
                    f"use SYMBOLS dict instead"
                )
    return issues
```

### 10.5 端口的 type 不够细

**症状**：LLM 在 Phase 3 给端口的 type 写得太宽（如 `Object` 不指定 fields）。

**应对**：
- prompt 强制要求 type 必须穷尽 fields
- Phase 4 impl 时，如果模块代码访问了 type 中没有的字段，拒绝

### 10.6 概念之间的偏序成环

**症状**：用户或 LLM 设置 `parent_concepts: [C_a]` 然后又设 `C_a.parent_concepts: [C_b]` 然后 `C_b.parent_concepts: [...原概念...]`。

**应对**：每次修改概念偏序时跑环检测。

### 10.7 跳转后下层不一致

**症状**：goto 到一个 Layer 2 的旧 commit 后，Layer 3 和 Layer 4 还在新版本，导致引用断裂。

**应对**：
- goto 时检查所有下层是否引用了已不存在的概念/符号
- 如果有，强制清空下层，标记为"需要重新生成"
- 警告用户："Lower layers were cleared. Run phase 3 and 4 to regenerate."

### 10.8 framework.js 不在仓库里

**症状**：用户初始化项目后没有 framework/，phase 5 失败。

**应对**：`konceptos init` 强制要求 `--template`，从 `templates/` 复制对应的 framework 到项目。

---

## 第 11 部分 — 测试基准

实现完成后，跑这个基准验证 v4 工作正常。

### 11.1 最小项目测试

```bash
# 1. Init
konceptos init test_project --template canvas2d
cd test_project

# 2. Write spec
cat > spec/main.md <<EOF
# Bouncing Ball

A red ball bounces inside a 800x600 canvas.

## Physics
- Gravity: 0.5 px/frame²
- Bounce damping: 0.8 (velocity multiplied by 0.8 on each bounce)

## Visuals
- The ball is rendered as a red circle of radius 20.
- The background is black.
EOF

# 3. Auto run
konceptos auto

# Expected:
# Phase 1: extracts ~5 symbols ($BALL, $GRAVITY, $BOUNCE_DAMPING, ...)
# Phase 2: ~3 concepts (C_ball_physics, C_visualization, ...)
# Phase 3: ~2-3 modules (BallPhysics, Renderer, ...)
# Phase 4: each module passes all laws
# Phase 5: output/main.html opens in browser, ball bounces

# 4. Verify
ls output/main.html
# Open in browser, see bouncing ball
```

### 11.2 中型项目测试（森林冰火人）

完整跑通森林冰火人需求。预期：

```
- Phase 1: 12-15 symbols
- Phase 2: 5-7 concepts, 15-20 laws
- Phase 3: 6-8 modules
- Phase 4: 1-3 模块需要重 impl 一次（law violation）
- Phase 5: 浏览器可玩游戏

总人工介入：1-2 小时（主要在 Phase 2 审核）
总 LLM 时间：30-60 分钟
```

### 11.3 演化测试

```bash
# 1. Complete a small project
konceptos auto

# 2. Modify ontology
konceptos repl
> ontology add $POWER_UP "Speeds up the ball"
> commit "added power-up symbol"

# 3. Verify lower layers marked stale
> status
# Expected: Layer 2-4 marked as "may be stale"

# 4. Goto previous commit
> log
> goto <previous_id>

# 5. Verify all layers restored
> ontology
# Expected: $POWER_UP no longer present
```

---

## 第 12 部分 — 与 v3 的兼容

v4 不要求重写 v3 项目。提供迁移路径：

### 12.1 v3 → v4 step 1

从 v3 的 `engine.py` 提取 `objects[oid]['spec_excerpt']`，调用 LLM 生成 ontology.yaml。

```bash
konceptos migrate-from-v3 v3_dag.json
```

### 12.2 v3 → v4 step 2

把 v3 的 `obj.responsibility` + `convention` 转化成 concepts.yaml 草稿。需要人审核，因为 v3 的 responsibility 不一定能直接对应 concept。

### 12.3 v3 → v4 step 3

把 v3 的 attributes 转化成 ports（type 从 v3 的 schema 字段直接复制）。

### 12.4 v3 → v4 step 4

逐步给 v3 转过来的 laws 加 check 函数。这一步最慢，但每次只需要做一条 law。

每个 step 完成后，v4 项目都是可用状态。不需要一次性切换。

---

## 第 13 部分 — 实现优先级清单

建议的实现顺序（按代码量从小到大）：

1. **util/yaml_io.py** — 几十行，YAML 读写
2. **util/hashing.py** — 十几行，端口 ID 计算
3. **layers/layer1_ontology.py** — 一百多行，最简单的层
4. **evolution/tree.py** — 两三百行，树结构
5. **llm/client.py** — 一百多行，OpenRouter API
6. **llm/prompts.py** — 几百行 prompt 模板
7. **phases/phase1_extract_ontology.py** — 一百多行
8. **cli.py** 的 ontology 命令 — 一两百行
9. **【M1 完成，可以测试】**
10. **layers/layer2_concepts.py**
11. **phases/phase2_design_concepts.py**
12. **【M2 完成】**
13. **verify/js_sandbox.py** — 一两百行，最难的部分
14. **verify/law_runner.py**
15. **verify/static_check.py**
16. **【M3 完成】**
17. **layers/layer3_ports.py**
18. **layers/layer4_modules.py**
19. **phases/phase3_design_modules.py**
20. **phases/phase4_impl_modules.py**
21. **phases/phase5_assemble.py**
22. **templates/canvas2d/** — framework.js 等
23. **【M4 完成，整个 v4 可用】**

---

## 第 14 部分 — 最终检查清单

实现完成后，逐项确认：

### 14.1 数据结构

- [ ] Ontology 符号有 description / spec_anchor / created_at / deprecated 字段
- [ ] 概念有 intent / laws / design_rationale / parent / child / deprecated 字段
- [ ] Law 有 id / statement / formal / check_file / spec_anchor / pos_example / neg_example 字段
- [ ] 端口的 ID 是 semantic_tag + type 的内容哈希
- [ ] 端口有 aliases 字段（不参与匹配）
- [ ] 模块有 implements_concepts / inputs / outputs / code_file / code_status 字段
- [ ] Commit 有 parent (Optional) / layer / state / upper_refs 字段

### 14.2 不变量

- [ ] Ontology 符号不可物理删除（只能 deprecate）
- [ ] Concept 和 law 不可物理删除（只能 deprecate）
- [ ] 端口 ID 由内容决定（改 type 自动产生新 ID）
- [ ] 模块代码不允许 `state.read/write` / `addEventListener` / DOM API
- [ ] check 函数不允许硬编码 `$SYMBOL` 字符串字面量

### 14.3 工作流

- [ ] Phase 1-5 可以分别运行
- [ ] `auto` 命令一路跑过所有 phase
- [ ] 每个 phase 结束后自动 commit
- [ ] 每个 phase 结束后显示总结，等待 [c/e/r]
- [ ] Law violation 时停下，给用户选项 [r/e/s/l/b/a]
- [ ] 重 impl 时反馈违反详情给 LLM

### 14.4 演化

- [ ] commit 创建新节点，parent 指向当前
- [ ] goto 正确恢复所有五层状态
- [ ] undo 跳到父节点
- [ ] tree 显示完整树结构
- [ ] prune 删除分支
- [ ] 没有 merge 命令

### 14.5 验证

- [ ] 模块代码静态检查（禁止字符串名、DOM）
- [ ] check 函数加载时验证 SYMBOLS 字典
- [ ] check 函数自验证（用 positive/negative example）
- [ ] impl 后跑所有相关 law check
- [ ] 全量 verify 命令

### 14.6 命令行

- [ ] `init` / `extract-ontology` / `design-concepts` / `design-modules` / `impl` / `verify` / `assemble` / `auto`
- [ ] REPL 模式
- [ ] 所有 show 命令
- [ ] 所有树操作命令
- [ ] llm last / llm prompt / llm regenerate

### 14.7 配置

- [ ] 项目配置 (.konceptos/config.yaml)
- [ ] 全局配置 (~/.konceptos/config.yaml)
- [ ] 环境变量 (OPENROUTER_API_KEY)

---

## 第 15 部分 — 总结

v4 的本质改进，用一句话概括：

> 把信息从"会被删除的地方"移到"分层结构上"，让信息守恒由结构强制执行，而不是依赖人的记忆。

具体来说：

```
v3 的失败模式：
  改 K 结构 → 信息住在被改的地方 → 信息消失 → 没人知道
  
v4 的工作模式：
  改 Layer N → 信息住在 Layer M (M<N) → Layer M 的约束验证 Layer N → 不通过则报警
```

三个机制协同支撑这个守恒：

```
组合子风格 ─→ 命名不再传染          (Layer 3 的内容哈希端口)
依值类型论 ─→ 验证从静态到行为      (Layer 2 的可执行 laws)
注释概念格 ─→ 信息从对象到概念      (Layer 2 的概念上挂 laws)
```

LLM 全自动是可能的，因为每个 phase 的输入是固定大小（相对于项目总规模）。人随时可介入，因为每个 phase 之间是显式的暂停点 + 树形 commit。

v4 不消除错误，但让所有错误集中在 Phase 2（设计概念和 laws 的阶段）——一个早期、低成本、可审核的阶段。一旦 Phase 2 通过，后面基本不需要人介入。

这是 v4 的全部设计和实现规格。Claude Code 拿到这份文档后，应该能直接开始实现，不需要再问"这里到底怎么做"。

如有疑问，按以下顺序查找答案：
1. 第 1 部分（数据结构）
2. 第 7 部分（关键算法）
3. 第 10 部分（已知陷阱）
4. 实在没有的，按"v4 的精神"判断：信息住在不会被删的地方，验证由结构强制。
