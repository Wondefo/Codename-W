# W · 对话即创作

一个「和 AI 一起写小说」的产品原型。作者用**第二人称**在故事里行动、说话、改设定；
AI 负责世界的反应、代价和时机。写出来的东西是**给作者自己收藏的**，不是给读者看的连载。

> 核心主张：**起点 → 作品 → 收藏**。
> 没有读者、没有榜单、没有互动数据。唯一的 KPI 是**不穿帮**。

三句话记住这个产品：

1. **记忆不是护城河，长期记忆是护城河。** 二十轮之后它还认得这个人，才叫作品。
2. **不能把用户变成一个必须先学会写作才能使用产品的人。** 他只要会说"我推开门"。
3. **像不像书不重要。** 作者是故事里的一个角色，他要沉浸在氛围里——悬疑小说就该有命令行的冷。

---

## 1. 现在能跑什么

| 能力 | 状态 | 在哪 |
|---|---|---|
| 起点库：内置世界 + 一句话生成 + 复制/编辑/删除 | ✅ | `/` |
| 写作页：说一句 → 世界反应 → 正文 → 记号 | ✅ | `/write` |
| 长期记忆：实体 / 事实 / 信念 / 事件四张表 | ✅ | `engine/world_engine.py` |
| 上下文包：预算裁剪 + 稳定前缀 + 降级阶梯 | ✅ | `engine/context_builder.py` |
| 改设定：`⟨故事外：…⟩` 记账不出文、`⟨圆场：…⟩` 当场补一段 | ✅ | `engine/directive.py` |
| 人名漂移检测与三选一裁决 | ✅ | `engine/nameguard.py` |
| 角色库：记忆健康度、知道/不知道、持有物、出场点名 | ✅ | `/cast` |
| 词条：术语自动起草定义，正文里可点 | ✅ | `engine/termdef.py` |
| 章节 / 书架 / 导出 HTML·EPUB | ✅ | `/shelf`、`/export` |
| 三种皮肤（暖 / 冷 / 命令行）| ✅ | `docs/theme.js` |
| 撤销这一轮 / 重写这一段 / 被改掉的段落留档 | ✅ | `/undo`、`/again` |
| 模型的思考保留在抽屉里，不进正文 | ✅ | `/thinking.json` |
| 多本书并行（同一进程内） | ❌ **只支持一本**，见 §12 |

---

## 2. 三十秒跑起来

```powershell
$py = "C:\Users\Administrator\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe"
$env:ZHIPU_API_KEY = "..."          # 或换成任何 OpenAI 兼容端点，见 docs/models.md
& $py engine\server.py --port 8777 --pack rainy-doll --budget 2200
# 浏览器打开 http://127.0.0.1:8777
```

- 换起点：`--pack <id>`（`packs/*.json` 的文件名）
- 从头开始：`--fresh`
- 换存档位置：`--state D:\somewhere\live.json`
- 不接模型也能跑界面：`--pack rainy-doll` 配合 `provider: "mock"`

服务启动时会**续写上次那本**。终端会打印：

```
准备世界（正文 glm-4.7 / 结算 glm-4-air / 起点 glm-4-plus）…
续写（2026-11-24 16:12:35，第 3 轮，12 段）
RUNNING http://127.0.0.1:8777
```

---

## 3. 一句话说清架构

> **一个世界状态，四个投影。**

```
                    ┌────────────────────────────┐
   起点 pack ───────▶│  World（四张表 + 三条规则） │◀──── 作者输入
   packs/*.json      └────────────┬───────────────┘
                                  │
        ┌─────────────┬───────────┼───────────┬─────────────┐
        ▼             ▼           ▼           ▼             ▼
      入口          写入         读取        整理          对外
   /open_entry   /plan,/apply  build_context  章节视图     export
```

每一轮的真实顺序（`server.py::App.say`）：

```
1. snapshot_prev(text)          拍一张世界快照，供"撤销这一轮"用
2. intent = directive.interpret 这句话是行动？改设定？还是系统指令？
3. plan/apply                   把这句话落成事件 + 事实变更
4. digest.make(aux)             让便宜模型挑"这一场真正相关的事实"并写清是谁的、针对什么
5. build_context(...)           裁剪出这一轮的上下文包（稳定前缀 + 随场景变化）
6. chat.ask(prose)              模型写正文；reasoning 单独返回，绝不混进正文
7. markup.mark(prose)           从正文里认出人名/术语，返回区间
8. settle(aux)                  从正文里结算"持有物 / 位置"（宁可漏记，不可错记）
9. next_beat()                  推导下一场的推进契约
10. save_state()                原子写 state/live.json
```

**这个顺序不能随便改。** 尤其是 6 之后才能 8：结算读的是已经写完的正文，不是意图。

### 领域核已经能单独跑

`engine/worldsvc.py` 把上面 2/3/5/8 四步（以及设定改写）拆成独立 HTTP 服务，
**不调模型、不需要 API key**。一本书 = 一个 json，进程内多本并存。

```powershell
& $py engine\worldsvc.py --port 8788
```

为什么要拆、十一个端点怎么用，见 [`docs/worldsvc.md`](docs/worldsvc.md)；
底座评估见 [`docs/substrate-eval.md`](docs/substrate-eval.md)。
`server.py` 仍是当前可玩的完整产品，暂时不动。

薄壳在 [`harness/`](harness/README.md)：Node、零依赖、支持流式，自带离线假模型。
它只做「读上下文 → 分类 → 裁决 → 写正文 → 结算」，提示词全部从服务取。

OpenCode SDK 那条路也实测过：能跑通（14 项断言），但每轮多一次工具往返、
内置工具要逐项删、插件加的 provider 列不出来，所以只留作嵌入备选，
见 [`docs/opencode-spike.md`](docs/opencode-spike.md)。

---

## 4. 数据模型：四张表

全部在 `engine/world_engine.py`，无外部依赖。

### entities（实体）

```python
Entity(
  id="jie", handle="杰克",      # handle 是正文里怎么写，id 是内部键
  name="黑杰克",                 # 全名
  aliases=["开膛手"],            # 别名 / 代号 / 编号 ← 正文里出现，也算这个人
  gender="男",                   # 男 / 女 / 其他 / 空=未定
  attrs={"身份": "监管者"},
  rules=["口癖：总是轻声哼歌"],   # 人设规则，进上下文
  notes="",
)
```

`handle ≠ name` 是刻意的：正文叫「赵将军」，档案里是「赵匡胤」。**称呼可以变，人不能变。**

### facts（事实）

```python
Fact(subject, attribute, value, level=L1..L4, scope="world"|"entity"|"private",
     status=ACTIVE|SUPERSEDED|STALE, event=<依据事件>)
```

- **L1 写下永不覆盖**。要改就作废旧的、新增一条（`revise()` / `retcon()`）。
- 同名同属性只能有一条 ACTIVE，冲突必须显式改写——不许悄悄覆盖。
- `scope=world` 的是"世界规则"，不允许任何人违背（物理法则、时间流速）。

### beliefs（信念）

```python
Belief(holder, fact_id, state=KNOWS|BELIEVES|DOUBTS|UNAWARE, basis_event, stale)
```

**"谁不知道什么"比"发生了什么"更重要。** 上下文包里那节「各人未知（禁说清单）」
就是从这张表算出来的。每个信念必须写明"他是怎么知道的"（`basis_event`），
否则没法在改写后判断哪些认知过期了。

### events（事件）

只追加，不修改。章节、撤销、审计都以它为底。

此外世界还挂着三样由作者控制的东西：

| 字段 | 作用 | 谁改 |
|---|---|---|
| `beat` | 这一幕要往哪走：他要 / 挡着的是 / 必须发生不可逆的事 | 作者可改，界面右栏 |
| `contract` | 写作规则：字数、回声、推进、禁选项 | 作者可改，抽屉里 |
| `glossary` | 词条：这个世界的专有名词 + 一句定义 | 作者增删改，AI 可起草 |

---

## 5. 上下文包：为什么要有"预算"

**模型窗口 ≠ 我们的预算。**

窗口（几十万 token）是 API 的硬顶；预算（默认 2200）是**这一场该带多少纸上桌**。
三个理由：

1. 摊得越多越容易看漏——越靠中间的越是如此，"禁说清单"被淹掉就等于没有。
2. 每轮都全量计费。
3. 越长越慢。一分钟一轮的写作是没法写的。

**这更是产品决定**：我们替作者判断"哪几条事实、哪几个人、哪些悬念值得带进这一场"，
判断本身就是价值。全塞进去等于聊天框。

### 包的结构（`build_context`）

```
# 世界规则（不可违背）        ┐
# 你（视角人物也是在场角色）   │ 稳定前缀：不变、可被缓存
# 在场人物（人设规则）        │
# 各人未知（禁说清单）        │
# 输出契约                   │
# 词条（含义以此为准）        ┘
# 这一幕要往哪走              ┐
# 这一场用得上的旧事（已归纳） │ 随场景变化
# 最近发生                   │
# 活跃悬念                   │
# 他现在                   ┘
```

超出预算时按 `LADDER` 依次裁：先砍「最近发生」的条数，再砍悬念，最后才动人设。
`/packet` 能看到模型这一轮**到底看到了什么**——写作页底部「它这一轮看到了 X / Y token」点开就是。

### 两处容易忽略的设计

- **词条进稳定前缀**，并且标着「含义以此为准」。自造词被模型改写的成本极高。
- **每轮先做一次归纳**（`engine/digest.py`）：让便宜模型把平铺的事实表变成几句
  「凛估计这次行动的把握是三成，有陷阱则两成」。否则正文模型会把"三成"挪用到别的事上。

---

## 6. 写入：三个通道

作者的话可能是三种东西，处理方式完全不同（`engine/directive.py`）：

| 写法 | 例子 | 世界 | 正文 |
|---|---|---|---|
| 行动 / 说话 | `我把折刀塞进兰手里。` | 记事件 | 写出来 |
| `⟨故事外：…⟩` | `⟨故事外：其实我是卧底警察⟩` | 记成事实 | **不写**，人物知道但不说破 |
| `⟨圆场：…⟩` | `⟨圆场：他上个月就见过这张脸⟩` | 记成事实 | 当场补一段过渡 |

**默认压着**（hold）。因为写早了可能正好，也可能毁掉局面——暴露身份、毁掉伏笔。
是否现在写出来，由作者决定，不由模型决定。

改设定之后，已经写过的段落要不要跟着改？`notice` 记"待处理"，作者回「改」时才动。
**作者拥有意图、L1 和重大选择；AI 拥有世界的反应、代价和时机。**
AI 可以让作者失败，但不能替作者选择。

---

## 7. 界面

五张页面，共用 `docs/ui-mockup.css` 和 `docs/theme.js`。

| 页面 | 路由 | 干什么 |
|---|---|---|
| 起点库 | `/` | 我的起点（可改可删）+ 公共起点库（可复制）+ 一句话生成 |
| 写作页 | `/write` | 正文、输入框、右栏（页边/推进/悬念/结算/指令/词条）、抽屉 |
| 角色库 | `/cast` | 记忆健康度、知道/不知道、持有物编辑、点名出场 |
| 收藏 | `/shelf` | 书脊、翻书、导出 |
| 起点编辑 | `/edit` | 标题、冲突、人物、规则、术语 |

写作页的右栏是**页边**：作者一边写，一边能看到"这一幕要往哪走""哪些悬念还活着"。
抽屉（「它这一轮看到了什么」）里是**完整上下文包 + 模型这一轮的思考**。

可用的 URL 钩子（调试/截图用）：`?theme=warm|cool|cmd`、`?see=1`（直接开抽屉）、
`?acts=1`、`?scroll=1`、`?q=`（预览稿）。

---

## 8. HTTP API

服务端是**单文件、无框架**的 `http.server`（`engine/server.py`，约 1500 行）。
除标注外都是 POST + JSON。

| 路由 | 方法 | 作用 |
|---|---|---|
| `/state` | GET | 当前文档快照：blocks、记号、右栏、成本、设置 |
| `/say` | POST | `{text, pack}` 写一轮 |
| `/again` | POST | `{pack}` 重写最后一段（恢复快照 + 重放同一句） |
| `/undo` | POST | 撤销这一轮，把输入还给作者 |
| `/edit.block` | POST | 直接改某一段 |
| `/packet` | GET | 这一轮的上下文包（分节 + token 统计） |
| `/thinking.json` | GET | 是否在生成 + 最近一次的思考（不加锁） |
| `/settings` | POST | `{thinking, budget}` |
| `/contract` | POST | `{echo, advance, no_meta, len_min, len_max}` |
| `/fact` | POST | `{subject, attr, value}` 改一条事实，空值=删 |
| `/belief` | POST | `{holder, fact, action:know|forget}` 让某人知道/忘掉 |
| `/cast.json` / `/cast.edit` | GET/POST | 角色库数据 / 改称呼·别名·性别·规则 |
| `/term` | POST | 词条增删改（`termdef` 可自动起草定义） |
| `/name/fix` `/name/alias` `/name/new` | POST | 人名漂移的三种裁决 |
| `/tension` `/beat` | POST | 悬念与推进契约 |
| `/summon` | POST | 点名"下一幕让她出场" |
| `/enter` | POST | `{id}` 换起点（会先把当前这本收进 `works/`） |
| `/custom` | POST | `{premise}` 一句话生成起点 |
| `/pack` | POST | `{pack}` 保存起点；**如果正是当前这本，会同步进世界** |
| `/pack.copy` / `/pack.delete` | POST | 复制公共起点 / 删除私有起点 |
| `/archive` | POST | 把当前作品收进书架 |
| `/works.json` `/work.json` | GET | 书架列表 / 单本内容 |
| `/export` `/export.epub` | GET | 导出 HTML / EPUB3 |

**所有写接口都带 `pack` 或走当前世界**——见 §12 的多标签页陷阱。

---

## 9. 文件地图

```
engine/
  world_engine.py     四张表 + 不变量 + revise/retcon/commit/belief   ← 核心，读它先
  context_builder.py  上下文包：分节、预算、降级、契约
  server.py           App + HTTP 路由（业务都在这里的 App 方法上）
  model_client.py     模型调用；Reply.text / Reply.reasoning 严格分开
  models.py           三个角色（prose/aux/pack）的配置读取
  pack.py             起点包 load/build/list/glossary
  custom.py           一句话 → 起点包
  directive.py        ⟨故事外⟩/⟨圆场⟩ 的识别、落账、圆场
  settlement.py       每轮结算：只认「持有物 / 位置」，白名单 + 值必须出现在正文里
  digest.py           每轮的事实归纳（给正文模型看的几句话）
  markup.py           从正文里认出人名/术语，返回区间（不拼 HTML）
  render.py           区间 → HTML（专名号、词条链接、对白样式）
  nameguard.py        人名漂移：缺席的人 + 出现在说话位置的词 → 三种裁决
  termdef.py          词条定义起草（一句话，只用世界里的规则）
  epub.py             EPUB3 导出
  entry_projection.py 入口投影（首屏三要素），demo 与测试用
  write_projection.py 写入投影（分类 → 裁决 → 增量），demo 与测试用
  worldsvc.py         领域核独立服务：十一个 JSON 端点，不调模型（多书并存）
  audit.py simulate.py experiment.py live.py   实验与压测脚本

harness/              薄壳（Node，零依赖）
  cli.mjs             开书 / 导入 / 单轮 / REPL
  round.mjs           一个回合的编排
  lib/worldsvc.mjs    worldsvc 客户端（只有 fetch）
  lib/model.mjs       OpenAI 兼容客户端，SSE 流式
  mock-openai.mjs     离线假模型（按提示词特征回话）

docs/
  ui-start.html  ui-live.html  ui-cast.html  ui-shelf.html  ui-book.html
  ui-edit.html   ui-models.html  manual.html
  ui-mockup.css  theme.js  popover.js
  product-design-v1.md      产品设计（为什么这么做）
  world-state-schema.md     状态层规格（四张表、十条不变量、七处坑）
  models.md                 换模型 / 分工
  worldsvc.md               领域核独立服务：端点、落盘格式、边界
  substrate-eval.md         底座评估：为什么换壳不换世界
  opencode-spike.md         OpenCode SDK 当壳的实测：能跑通，不当默认

spikes/opencode/          SDK 验证脚本（spike.mjs / mock-model.mjs）
packs/     起点包（*_trash/ 是删掉的，可捞）
works/     书架：每本一个 json（正文 + 卡片 + 夹页）
state/     live.json 当前这本；live-<pack>.json 是换起点时留下的
           worldsvc/<id>.json 是独立服务里的书（一本书一个文件）
config/    models.json（harness 风格：model / small_model / agent.pack）
tests/     125 条断言
```

---

## 10. 模型

三个角色，各用各的（`config/models.json` 是 harness 风格：`model` / `small_model` / `agent.pack`，详见 `docs/models.md`）：

| 角色 | 干什么 | 要点 |
|---|---|---|
| `prose` | 写正文 | 要语感，贵一点值得 |
| `aux` | 结算 / 归纳 / 抽 JSON | 越便宜越好，一次写作只多几百 token |
| `pack` | 一句话生成起点 | 要结构化输出 |

**推理模型的两个坑**（都踩过）：

1. `reasoning_content` 会吃掉 `max_tokens`。900 的预算下正文只剩 4 个字。
   开思考时把 `max_tokens` 给到 6000，正文才有空间。
2. 思考有时会漏进 `content`。`server.looks_like_reasoning()`
   （英文词 ≥5 个 / 出现 "Let me, The scene" / 连续英文 ≥14 字母）命中就丢弃重试。

作者的开关：顶栏「深思：开/关」（按作品保存），抽屉里「上下文预算」。

---

## 11. 测试

```powershell
$py = "C:\Users\Administrator\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe"
foreach ($f in Get-ChildItem tests\test_*.py) { & $py $f.FullName }
```

125 条断言，全部离线、不花 token：

| 文件 | 守什么 |
|---|---|
| `test_world_engine.py` (14) | 四张表的不变量：L1 不覆盖、事件只追加、同名事实唯一 |
| `test_write_projection.py` (15) | 一句话怎么变成事实变更 |
| `test_entry_projection.py` (13) | 冷启动 / 再打开 / 50 轮后的首屏 |
| `test_name_check.py` (10) | 起名检查（GB2312 分级当频率表） |
| `test_nameguard.py` (6) | 人名漂移的三种裁决 |
| `test_epub.py` (9) | EPUB 结构、mimetype 必须第一个且不压缩 |
| `test_state.py` (9) | 存档往返、原子写、坏文件不崩 |
| `test_startup.py` (3) | **换起点不丢旧档**（同名先让位）、mock 不要求密钥 |
| `test_pack.py` (9) | 起点包加载、可见性、构建 |
| `test_models.py` (12) | harness 配置解析、`{env:VAR}`、保存往返、密钥来源 |
| `test_pages.py` (6) | 页面里没有字面 `\n`、有 theme.js 就必须初始化 |
| `test_scripts.py` (3) | **每个页面的内联 JS 都要能过 `node --check`** |
| `test_worldsvc.py` (10) | 多书并存、无密钥可跑、结算闸门、改名、提示词、归纳与圆场、旧档导入、HTTP 端点 |
| `test_harness.py` (6) | 薄壳 JS 能解析、壳里不抄提示词、假模型五类回复合契约、spike 不抄提示词、⟨圆场⟩ 不丢 |

`test_scripts.py` 是血的教训换来的，见下一节。

---

## 12. 事故档案（改之前先读这一节）

这些坑都真踩过，每条都留了防线。

### ① 用字符串替换改页面 → 页面白屏

用 PowerShell 的 `.Replace()` 改 HTML 里的 JS，单引号被写成两个：

```js
await fetch(''/fact'', {...})     // 整段脚本语法错误，页面永远"读取中…"
```

同类事故还有 `\n` 字面量、`.row` 类名撞车。**三类防线**：
`test_pages.py` 查字面 `\n`；`test_scripts.py` 用 `node --check` 逐页解析；**改页面请用编辑工具，不要用替换**。

### ② 一个进程只装得下一个世界 → 两本书会串

写作区是单进程、单 `App`、单 `World`。开着两个标签页各写一本时，
旧页面发来的字会落进当前那本，正文和世界都会混。

已经发生的真实损伤：某本《第五人格》里出现了《乱世迷途》的 18 段，
存档的"世界"也变成了赵将军那一套。修复方式是拆开 + 进书架。

现有防线：
- 前端每次写都带 `pack`，服务端比对，不同就 `409`；
- 页面收到 `409` 弹出横幅「写作区已经换成《…》，刷新这一页」；
- 存档里记 `world_ids`（这本书有哪些人），加载时对不上就当成另一本。

**别把这三个拆掉。** 想真正支持多本并行，只能一个世界一个进程（或进程内多 App 实例 + 路由）。

### ③ 预算不是窗口

见 §5。把 `--budget` 调到 6000 不会更聪明，只会更慢更贵。

### ④ 思考会漏进正文

见 §10。别把 `reasoning_content` 当 `content` 用；别为省事把 `max_tokens` 调小。

### ⑤ 存档"存到旁边" vs "收进书架"

换起点时旧存档被移动成 `state/live-<pack>.json`，但**不会自动进书架**。
`App.archive_state()` 负责把它转成 `works/*.json`。两件事都要做，否则书架上找不到。

### ⑥ Python 里 `world.to_dict()["entities"]` 是 list 不是 dict

不同地方两种形态都出现过。写代码时先判类型：
```python
ents = (d.get("world") or {}).get("entities") or []
ids = sorted(ents) if isinstance(ents, dict) else sorted(x["id"] for x in ents)
```

### ⑦ 思考块不要进时间线

曾经把 `reasoning` 当普通段落 push 进 blocks，旧页面不认识这个 kind，
直接把它渲染成正文——作者看到满屏英文。思考只进 `self.thoughts`，只在抽屉里出现。

---

## 13. 不许破坏的东西

1. **L1 永不覆盖**；事件只追加；同名事实唯一。
2. **`handle` 与 `name` 分离**，别名也算同一个人（辨认时要把 aliases 一起查）。
3. **结算宁可漏记，不可错记**：只认白名单属性，值必须出现在正文里。
4. **改设定默认压着**，是否写进正文由作者决定。
5. **思考绝不进正文**，也不进导出。
6. **正文里不出现元信息**（选项、"可能的走向"）——那是界面的事。
7. **存档原子写**：先写 `.tmp` 再 `replace`，别让断电毁掉一本书。
8. **导出不依赖服务**：`epub.py` / `render.py` 只吃数据。

---

## 14. 还没做（按价值排序）

1. **多本并行**：服务层已经做到（`worldsvc` 一本书一个文件），还差把它接回界面。
2. **章节装订**：章节是事件区间的视图，界面还没有。
3. **从书架复活**：起点删了就只能读；可以从正文反推一个起点，但会粗。
4. **重写旧段落**（不只是最后一段）——要设计成"夹页"，不能假装时间倒流。
5. **移动端打磨**：抽屉、右栏在小屏上还挤。
6. **真人 20 轮验收**：产品承诺是"不穿帮"，这个数还没在真人身上量过。
7. **eval harness**：20 轮脚本 + 禁说泄漏 / L1 违背 / 人名漂移，打 `worldsvc` 的端点即可。

---

## 15. 给接手者的三条建议

1. **先读 `engine/world_engine.py` 和 `engine/context_builder.py`**，再看 `server.py`。
   业务几乎都在 `App` 的方法里，路由只是壳。
2. **改完必须跑 `test_scripts.py`**，它替你看页面里那些肉眼看不出的语法错。
3. **不确定的设计问题去看 `docs/product-design-v1.md`**，那里记着为什么是现在这样
   ——包括被否掉的方案（揭示触发机制、选中正文收词条、任意轮回溯）。

---

## 16. 三组数字（早期实测，仍然有效）

**命名形态**（`name_ab.py`，只改名字）：蘭 28% / 兰 97% / 阿兰 100% / 蘅 92%
→ 角色名用**简体常用字、优先双字**。

**100 轮增长**（`simulate.py`）：世界长 21×，全量包长 9.3×，**裁剪包只长 1.3×**。

**真模型 20 轮**：56 次调用、45k tokens、94 秒；确认知识越界 0 次；
但人名会漂——这正是 `nameguard.py` 存在的原因。

---

## 授权与密钥

- API key 只从环境变量读（`$env:ZHIPU_API_KEY`），不写进仓库。
- `runs/`、`.env` 已在 `.gitignore` 里。
- 聊天里贴过的 key 建议轮换。
