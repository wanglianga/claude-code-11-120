# 乐谱编排与排练工作台（Score Workbench）

纯浏览器端的简化记谱编排与排练工具：React + TypeScript + SVG + Web Audio + IndexedDB，无后端、无外部服务、无登录。

## 功能与题目要求对照

| 题目要求 | 实现位置 |
| --- | --- |
| 4/4 拍，每拍 480 刻，事件起点/正时值为 120 刻倍数，同声部不交叠、不越小节 | `src/model/constants.ts`、`src/model/project.ts`（`validateEvent` 量化与交叠校验） |
| 越界长音先拆到相邻小节，稳定连音组保持同组同高、时段连续，演奏只发声一次并持续到组末 | `splitAtBars`、`collectSoundedItems`（`src/model/project.ts`） |
| 音名目录 C3–C6 含单升单降；频率 440×2^((半音-69)/12)，声音只由半音编号决定；和弦同时起声 | `src/model/pitches.ts`、`src/audio/AudioEngine.ts` |
| 空档显示休止；可输入休止、单音、和弦，改时值，移动小节，撤销/恢复 | `EditorPanel`、`EventList`、`ScoreView`、`ProjectHistory` |
| 同时点对齐、先后不倒置、邻列最小列距 20px；统一比例与局部补间距两种布局，记录布局宽与更新范围 | `src/model/layout.ts`、`src/model/sampleLayout.ts` |
| 谱面距离不等于声音时间：速度按分段拍数换算，不能用图上距离计时 | `src/model/tempo.ts`（`tickToSeconds`/`secondsToTick`） |
| 小节起点设正数速度，未设则继承此前速度 | `setTempo`、`buildSegments`、`bpmAt` |
| 播放头/当前音/连音组联动；暂停或定位停止旧声音，并从目标处仍在持续的组恢复剩余时长 | `AudioEngine`（`play/pause/seek`）、`ScoreView` |
| 播放中编辑进入待采用稿，下次启动再用，旧结束事件不得推进新播放 | `useWorkbench.persistEdit`、`AudioEngine.markPendingAdoption`、IndexedDB draft 键 |
| 导出工程 JSON 与带时间说明的 SVG 谱页 | `src/model/export.ts` |
| 代码生成的音符图形与虚构谱例 | `src/model/notation.ts`、`src/model/sampleProject.ts` |

### 布局样例（题目给定数据）

内容起点 0、1/4、1、2、3 拍及末线 4 拍，包围框与留白合计最小列距 20px、忽略共同边距：

- 统一比例布局：实测宽 **320px**（要求 ≥320）；
- 局部补间距布局：实测宽 **100px**（要求 ≤100）。

工具栏实时显示该读数；断言见 `src/model/layout.test.ts`。

## 目录结构

```
src/
  model/      领域模型：刻/音名/速度/编辑/连音组/布局/导出/虚构谱例（纯函数，含单测）
  audio/      Web Audio 播放引擎（含假 AudioContext 单测）
  storage/    IndexedDB 正式稿/待采用稿存储（含单测）
  components/ React/SVG 界面组件
  state/      useWorkbench 状态钩子（历史、持久化、播放联动）
```

## 本地开发与启动

要求 Node 22（容器固定 `/opt/node-22`）。npm 源已配置为 npmmirror。

```bash
npm install                      # 安装依赖
npm run dev                      # 开发服务器，默认 http://localhost:5173
npm run test:run                 # 一次性运行全部测试（vitest）
npm run build                    # 类型检查 + 生产构建到 dist/
npm run preview                  # 本地静态预览构建产物，http://localhost:4173
```

### 一键容器启动

```bash
docker compose up --build        # 构建并启动，浏览器访问 http://localhost:8080
```

多阶段 Dockerfile：Node 构建静态产物 → nginx 托管（含 SPA 回退与健康检查）。

## 测试账号

无。本应用为纯前端本地工程，不包含认证体系；所有工程数据保存在浏览器本地 IndexedDB（库名 `score-workbench-db`），不向任何服务器发送数据。

## 手动验证方式

1. 打开应用即载入内置虚构谱例：两个声部（旋律/伴奏）、4 小节，含跨第 1–2 小节连音组、空小节、第 4 小节提速到 160 BPM。
2. 在右侧选择声部 → 选小节/拍/八分偏移与时值 → 在音名目录点选一个或多个半音编号 → “写入单音/和弦”或“写入休止”；交叠或非 120 刻倍数会被拒绝并提示。
3. 在事件列表改时值（连音组自动重切）或删除；用“前移/后移”移动小节；用“撤销/恢复”回滚。
4. 切换“统一比例 / 局部补间距”，观察最密小节宽度变化与顶部布局宽、更新范围读数；播放声音时间不变。
5. 播放/暂停/停止，点击谱面定位：播放头与当前音（琥珀色高亮、连音线变色）联动；暂停后再播放只重播剩余时长。
6. 播放过程中写入事件：出现“待采用稿”横幅，当前发声不被打断，旧结束事件不会推进新播放；下一次播放即按新稿重建发声序列。点击“停止”结束本次会话时草稿转正并清除；若未停止直接关闭页面，下次打开会自动从草稿恢复（页面顶部有提示）。
7. 工具栏导出 `.json` 工程与 `.svg` 谱页（SVG 注释与 `data-sound-time` 标注每个事件的声音时间秒数、速度分段与合并后的发声序列）。

## 已执行的验证与结论

以下均在本容器内实际执行：

- `tsc --noEmit`：类型检查通过，无错误。
- `vitest run`：**9 个测试文件、45 个用例全部通过**，覆盖：
  - 音名目录 37 个半音、升降异名、频率公式（`pitches.test.ts`）；
  - 速度继承、分段拍数换算、快改速度、秒↔刻可逆（`tempo.test.ts`）；
  - 量化校验、交叠拒绝、越界拆分连音组、整组删除/重切、移动小节、撤销恢复（`project.test.ts`）；
  - 320px/100px 布局样例、同拍对齐、列距约束、更新范围、播放头插值（`layout.test.ts`）；
  - 虚构谱例的空小节、跨小节连音、同拍事件、提速、发声顺序（`sampleProject.test.ts`）；
  - JSON 往返与 SVG 时间说明（`export.test.ts`）；
  - IndexedDB 正式稿/草稿保存重开一致性（`idb.test.ts`）；
  - 连音组单次发声、暂停/定位剩余时长、待采用稿不推进旧序列、布局不影响调度时刻（`AudioEngine.test.ts`）；
  - React 集成：渲染、撤销/恢复落库、播放中编辑与播放中撤销、重开采用草稿（`App.test.tsx`）。
- `vite build`：生产构建成功（49 个模块，产物在 `dist/`）。
- `vite preview` 后 `curl` 首页返回 `HTTP 200`。
- 容器内未安装 Docker 守护进程，`docker compose up` 的镜像构建未在本环境实跑；Dockerfile/compose 配置已交付，可在具备 Docker 的环境一键启动。
