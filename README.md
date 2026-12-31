# Cassie

> Edit AI video like layers — change one subject, keep the rest intact.

Cassie is an open-source **semantic video editor** exploring a controllable middle layer between raw video frames and generative models. Instead of re-rolling an entire clip from a prompt when you only want to shift an entrance timing or recolor a single prop, Cassie parses video into a **Semantic Graph** (subjects, lifecycles, relationships, and hard locks) and routes edits through a deterministic **Harness** state machine so only affected subjects and frames are recomputed.

### Architecture at a Glance

```text
Existing Video / Script / Storyboard
  → Semantic Graph (Subjects · Lifecycles · Relations · Locks)
  → Direct Timeline Manipulation or Natural-Language Edit
  → Harness State Machine (Bind → Track → Impact Analysis → Lock Check → Compile Patch)
  → Localized Regeneration (Affected Subjects & Frames Only)
```

### Quick Start

```bash
npm install
npm start [project.cassie.json]   # runs doctor checks and opens the editor (defaults to sample project)
```

- Run diagnostics only: `npm run doctor`
- Enable open-vocabulary object detection: `npm run setup:detector` (or start the SAM 3 service in [servers/sam3](servers/sam3/README.md))
- Connect external coding agents via MCP: `cassie mcp <project.json>` (see [skills/cassie](skills/cassie/SKILL.md))
- Architecture & runtime docs: [docs/architecture-v2.md](docs/architecture-v2.md) · [docs/studio-runtime.md](docs/studio-runtime.md)

*Status: Active open-source experiment. Core runtime includes Semantic Graph, Harness transaction layer, local media import, timeline editing, undo/redo, and FFmpeg export baseline.*

---

## 中文说明：像编辑图层一样编辑视频

每一个用 AI 生成过视频的人，大概都经历过这个瞬间：

模型帮你生成了一段漂亮的 15 秒视频，整体已经很接近想要的感觉，只剩三个小地方要调。

你想把产品出现的时间提前 2 秒——却发现视频里的香水瓶没有名字。它没有上场时间，没有退场时间，只是几百帧画面里的一团颜色，选不中，也没法直接挪动。

你想把香水瓶从紫色改成蓝色——结果改个颜色就得重生成整段视频。你输入新提示词、按下生成，然后祈祷人物的脸别变、构图别崩、音乐卡点别错位。

最后折腾三个小时，对着预览页沉默一会儿，还是回到对话框里打出那句：算了，再抽一次吧。

生成一段视频越来越容易，精准修改一段视频却依然像赌博。

### 为什么照片可以改，视频不能？

在 Photoshop 或 Figma 里，我们从来不怕修改——点中元素、换图、挪位置、删图层，其余部分纹丝不动。支撑这套体验的，是**图层系统给每样东西都起了名字**。

目前大多数 AI 视频工作流只有三步：`用户意图 → Prompt → 视频`。第一次生成够快，但只要想微调，Prompt 就会被重新理解、每一帧重新计算，原本满意的表情、运镜和卡点跟着一起漂移。中间缺少一层让对象拥有独立身份的结构层。

### 给视频里的每样东西建立档案：Semantic Graph

传统剪辑软件把时间、声音和转场管得极细，但它们并不知道“画面里的香水瓶和旁边的手是手持关系”，也不知道“改瓶子颜色时环境反光要不要跟着变”。

Cassie 在像素之上建立了一棵语义结构树（**Semantic Graph**），为每个对象记录四类信息：
- **身份**：人物、产品、Logo、场景或道具；
- **生命周期**：从哪一秒上场、哪一秒退场；
- **关系**：手持、注视或彼此独立；
- **硬锁（Locks）**：人物脸型、品牌 Logo、音乐卡点等严禁漂移的约束。

一句话概括：**改主体，不伤关系；改关系，画面自动重排。**

### 第一阶段聚焦六件最常用的局部修改

1. **选中主体直接修改**：点选具体对象下达局部指令，不必重写整段提示词。
2. **拖动生命周期轨**：提前或延后对象进出场，锁定内容保持不动。
3. **局部替换并保身份**：替换外观或材质时，保持跨镜头身份一致。
4. **硬锁保护**：编译补丁前自动校验锁定项，改瓶子颜色不动人物面部。
5. **级联影响分析**：由 Harness 状态机自动评估手持关系、构图与状态轨联动。
6. **确定性拖动 + 局部生成分工**：时间平移走确定性时间轴操作，大幅运动或风格重构才调用模型，且严格限定在受影响的主体与帧范围内。

### 跨项目的视频资产库

对象拥有独立名字之后，就可以像设计系统里的组件一样跨项目复用：用 `@Mia`、`@Nocturne_Bottle` 引用人物身份、材质参考与场景光照——换场景不换身份，改创意不改资产。
