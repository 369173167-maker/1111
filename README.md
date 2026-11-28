# 1111
学习通自动连播视频脚本
本脚本代码全由deepseek写，由于环境不同该脚本可能失效
# 学习通辅助工具 v1.1（播放辅助 + DeepSeek AI 答题）

一个运行在 Windows 上的本地辅助工具：

- **v1 原有能力完整保留**：用 Python + Playwright 驱动 Microsoft Edge，识别学习通播放器、
  自动播放、状态监控、异常提醒、允许范围内的倍速、视频结束后进入下一节；
- **v1.1 新增**：DeepSeek AI 题目分析（单选/多选/判断/填空）、第一次分析 + 第二次独立复核、
  结构化 JSON、答案与解析展示、明确授权练习环境下的自动作答、统计与诊断。

> **合规边界（设计前提）**
> - 不修改服务器数据，不伪造观看时长、学习进度或任务点；
> - 不绕过平台播放限制、考核规则、倍速限制；
> - 不调用任何未经验证的学习通接口；
> - 不保存、不读取、不输出账号密码，登录完全由你在浏览器里手动完成；
> - **正式考试、受限测评、评分任务不启用无人值守自动提交**；
> - 自动作答仅限“明确授权的非评分练习环境”，默认只分析、不选择、不提交。

---

## 0. 三步开始（内置 Python 分享包）

1. 解压到任意目录（路径别太长）。
2. 双击 **`登录.bat`**，在 Edge 窗口里扫码/登录学习通（只需一次）。
3. 双击 **`启动.bat`** 使用播放辅助；要 AI 答题则先双击 **`配置DeepSeek.bat`**，
   再打开题目页，双击 **`AI答题.bat`**。

> 分享包内已带 Python 3.13.7 + Playwright 1.65.2，接收者不用装 Python，
> 也不需要 `playwright install`；程序直接驱动系统自带 Microsoft Edge。
> 压缩包里**不含任何人的账号、密码、登录态或 API Key**。

详细步骤见 [docs/安装教程.md](docs/安装教程.md)，API Key 见
[docs/API配置教程.md](docs/API配置教程.md)，AI 答题见
[docs/AI答题使用说明.md](docs/AI答题使用说明.md)。

---

## 1. 当前实现状态（诚实说明）

| 模块 | 内容 | 状态 |
| --- | --- | --- |
| v1 播放 | Edge 启动 / CDP 连接 / 断线重连 | ✅ v1 已实测，v1.1 回归通过 |
| v1 播放 | 播放器识别、状态、进度、倍速档位 | ✅ v1 已实测（真实页面） |
| v1 播放 | 自动播放、异常暂停/卡顿/加载失败检测 | ✅ v1 已实测 |
| v1 播放 | 目录识别、下一节、非视频任务停止 | ✅ v1 已实测；v1.1 回归通过 |
| v1.1 AI | DeepSeek 官方 API、JSON Output、重试/脱敏 | ✅ 用本地模拟服务测试 29 项（未用真实 Key 联调） |
| v1.1 AI | API Key DPAPI 加密存储、环境变量、脱敏 | ✅ 21 项测试 |
| v1.1 AI | 双分析 + 双复核 + 人工确认 | ✅ 40 项测试 |
| v1.1 题目 | 单选/多选/判断/填空、跨 iframe、指纹 | ✅ 23 项测试（模拟学习通结构） |
| v1.1 执行 | 环境守卫、五道锁、评分任务阻断 | ✅ 23 项测试 |
| v1.1 执行 | 填写/校验、有界提交、题目变化中止、判题读取 | ✅ 37 项测试 |
| v1.1 编排 | 完整链路、统计、提交失败不重提 | ✅ 46 项测试 |
| v1.1 统计 | 计数、真实正确率、持久化、损坏恢复 | ✅ 38 项测试 |
| v1.1 CLI | Key 导入/状态、模型切换、连通性、统计 | ✅ 24 项测试 |

**未宣称已完成的部分**：

- 没有用真实 DeepSeek Key 做线上联调（开发环境无 Key）；客户端按官方
  `chat/completions` + JSON Output 协议实现，并用本地模拟服务覆盖请求/响应/错误路径。
  你配置 Key 后请先运行 `--ai-test`。
- 没有在真实学习通账号上做“答题页面”实测（避免触碰评分任务）；题目识别基于
  学习通常见结构（`.questionLi` / `.TiMu` 等）的模拟页验证。若你的页面版本不同，
  用 `--diagnose-quiz` 导出结构后调整 `quiz.selectors`。
- v1 的真实页面播放测试结论仍以 [docs/测试报告.md](docs/测试报告.md) 为准。

---

## 2. 环境要求

- Windows 10 1903+ / Windows 11；
- Microsoft Edge（系统自带即可；v1 实测 158）；
- 能访问学习通；AI 功能还需能访问 `https://api.deepseek.com`；
- 源码运行需要 Python 3.11+（开发测试 3.13.7 / 3.15.2）。

分享包已内置 Python，接收者无需安装；只有从源码运行才需要：

```powershell
python -m pip install -r requirements.txt
```

`requirements.txt` 只有 `playwright>=1.45.0`。**不要**执行 `playwright install`：
本工具直接驱动系统 Edge。

---

## 3. 首次使用

### 3.1 登录学习通（只需一次）

```powershell
python main.py --login
```

- 打开独立配置目录 `.edge-profile` 的 Edge，不影响日常浏览器；
- 在窗口中完成登录（扫码或账号密码，程序不读取密码）；
- 登录态保存在 `.edge-profile`，以后直接运行即可。

### 3.2 配置 DeepSeek（用 AI 功能才需要）

```powershell
python main.py --ai-set-key
python main.py --ai-test
```

- Key 用 **Windows DPAPI** 加密保存到 `secrets/deepseek_key.bin`；
- 不写入源码、`config.json`、日志、统计；
- 也可用环境变量 `DEEPSEEK_API_KEY`（优先级高于文件）；
- 详细步骤与常见错误见 [docs/API配置教程.md](docs/API配置教程.md)。

### 3.3 播放辅助（v1 功能）

在 Edge 中打开具体视频小节，然后：

```powershell
python main.py
```

程序找到带视频的标签页，每 10 秒输出状态；视频结束后按目录地址打开下一节，
进入后立即检查任务点：有“视频”就切页签播放，没有就停住、不点击任何任务。

> 运行期间让 Edge 窗口保持前台。学习通检测到窗口失焦会自己暂停，这是平台行为；
> 工具不会在窗口切走时偷偷续播。

### 3.4 AI 答题

在 Edge 中打开题目页面，然后：

```powershell
# 只分析当前页面一次（绝不自动提交）
python main.py --ai-once

# 持续分析（默认只分析）
python main.py --ai-quiz

# 查看统计
python main.py --stats
```

输出示例：

```text
[分析中 1/4] 单选题｜以下哪个是 Python 的官方包管理工具？
[第一次分析] 答案：A. pip｜理由：pip 是 Python 官方包管理工具……
[第二次复核] 独立答案：A. pip｜答案一致：是｜选项对应：正常｜逻辑：通过｜人工确认：不需要
[结论] [通过] 自检通过｜两次独立分析一致；题干、选项对应与答案逻辑均通过复核
```

需要人工确认时，会明确打印原因（两次答案不一致、模型自述不确定、题型不符、
选项越界、填空数不匹配等），并且**整页不自动提交**。

---

## 4. AI 双重检查是怎么做的

1. **第一次请求**：只给题干、选项、题型、空数，要求返回 JSON：
   `question_type`、`answer`、`reasoning`、`uncertain`、`uncertain_reason`；
2. **代码结构校验**：答案必须在选项范围内；单选只能一个；判断必须是明确对/错；
   填空题答案数量必须等于空数；
3. **第二次请求**：独立的复核器，先独立作答，再核对题干限制词、选项字母与文字对应、
   答案逻辑；返回 `independent_answer`、`consistent`、`option_mapping_ok`、
   `logic_ok`、`needs_human`、`issues`；
4. **代码一致性校验**：第二次独立答案必须与第一次**规范化后完全一致**，
   且复核字段全部通过、`issues` 为空、`needs_human` 为 false；否则转人工确认；
5. **不采用模型自称正确率**：即使模型输出 `confidence: 0.99`，只要两次答案不一致，
   仍然标记人工确认；统计文件也不记录这类字段。

---

## 5. 自动作答的五道锁

自动选择/提交默认关闭。必须**同时**满足：

1. `config.json` → `quiz.execution_mode = "practice_auto"`；
2. `config.json` → `quiz.practice_auto_enabled = true`；
3. 命令行 → `--authorize-practice`；
4. URL 命中 `quiz.practice.allowed_url_patterns`；
5. 页面出现 `quiz.practice.markers` 中的非评分练习标记。

并且**不能**命中任何评分任务特征（考试/测验/作业/限时/交卷/得分…）。
正式考试、受限测评、评分任务即使五条全满足也不会自动提交。

启用示例（仅用于你自己的非评分练习页）：

```jsonc
"quiz": {
  "execution_mode": "practice_auto",
  "practice_auto_enabled": true,
  "practice": {
    "allowed_url_patterns": ["https://你的练习站点/practice/"],
    "markers": ["练习模式", "非评分"]
  }
}
```

```powershell
python main.py --ai-quiz --authorize-practice
```

> 不确定就不要开。保持默认 `assist`，AI 只给参考答案，你自己填。

---

## 6. 命令说明

| 命令 | 作用 |
| --- | --- |
| `python main.py` | 连接/启动 Edge，进入播放监控（v1 默认） |
| `python main.py --url <URL>` | 先打开指定课程页再监控 |
| `python main.py --login` | 只启动 Edge 供人工登录 |
| `python main.py --once` | 只读一次播放器状态（v1 自检） |
| `python main.py --diagnose` | 导出播放器/目录结构诊断 |
| `python main.py --ai-set-key` | 安全配置 DeepSeek API Key（DPAPI） |
| `python main.py --ai-set-key --ai-key-from-env` | 把环境变量 Key 导入 DPAPI |
| `python main.py --ai-key-status` / `--ai-config` | 查看 AI 配置与脱敏 Key 状态 |
| `python main.py --ai-model [MODEL]` | 查看/切换模型并写回 `config.json` |
| `python main.py --ai-test` | 测试 DeepSeek 连通性 |
| `python main.py --ai-quiz` | AI 答题助手（默认只分析） |
| `python main.py --ai-once` | 只分析当前页面一次（绝不提交） |
| `python main.py --authorize-practice` | 本次运行明确授权非评分练习自动作答 |
| `python main.py --diagnose-quiz` | 导出题目识别诊断（只读） |
| `python main.py --stats` | 查看统计 |
| `python main.py --stats-export <PATH>` | 导出统计 JSON |

---

## 7. 配置说明（config.json）

### 7.1 v1 配置（保持兼容）

```jsonc
{
  "browser": {
    "edge_path": "",                  // 留空自动探测
    "remote_debug_port": 9333,        // 端口冲突时换一个
    "user_data_dir": ".edge-profile", // 登录态目录
    "start_url": "https://i.chaoxing.com"
  },
  "player": {
    "poll_interval": 1.0,
    "autoplay": true,
    "mute": true,
    "auto_resume_on_pause": true,
    "stall_timeout": 20,
    "allowed_rates": [0.75, 1.0, 1.25, 1.5, 2.0],
    "end_tolerance": 1.0
  },
  "course": {
    "auto_next": true,
    "next_mode": "url",               // url=按目录直接打开；button=点平台按钮；auto=先按钮
    "on_incomplete_taskpoint": "next"
  }
}
```

### 7.2 v1.1 AI 配置

```jsonc
"ai": {
  "base_url": "https://api.deepseek.com",
  "model": "deepseek-flash",
  "models": ["deepseek-flash", "deepseek-v4-flash", "deepseek-v4-pro"],
  "temperature": 0.2,
  "check_temperature": 0.0,
  "max_tokens": 1600,
  "timeout": 60,
  "max_retries": 2,
  "json_mode": true,
  "dual_check": true,
  "api_key_env": "DEEPSEEK_API_KEY",
  "key_store": "secrets/deepseek_key.bin",
  "thinking": ""
}
```

**不要把 API Key 写进这个文件**；本工具没有 `api_key` 字段，也不会读取它。

### 7.3 v1.1 答题配置

```jsonc
"quiz": {
  "execution_mode": "assist",        // assist=只分析；practice_auto=授权练习可自动
  "practice_auto_enabled": false,    // 必须显式改 true
  "submit_max_attempts": 1,          // 硬上限 3
  "submit_timeout": 12,
  "max_questions_per_run": 50,
  "practice": {
    "allowed_url_patterns": [],
    "markers": ["练习模式", "非评分", "不评分", "非考核", "practice"],
    "require_url_match": true,
    "require_marker": true
  },
  "graded": {
    "url_patterns": ["/exam/", "exam-ans", "examid=", "testpaper", "/work/", "workid=", "homework", "dohomework", "chapter/test", "ks/exam"],
    "text_markers": ["考试", "测验", "作业", "评分", "交卷", "限时", "剩余时间", "得分", "正确答案"]
  },
  "grading": {
    "enabled": true,
    "require_all_marked": true,
    "correct_text": ["回答正确", "本题正确", "答对"],
    "wrong_text": ["回答错误", "本题错误", "答错"]
  },
  "selectors": { "...": "题目选择器，可用 --diagnose-quiz 调整" }
}
```

### 7.4 统计配置

```jsonc
"stats": {
  "dir": "data",
  "file": "stats.json",
  "autosave": true
}
```

---

## 8. 统计口径

`python main.py --stats` 输出：

```text
题目总数            : 4
AI 分析数量         : 4
自检通过数量        : 3
人工确认数量        : 1
实际判题正确率      : 75.00%（3/4）
API 调用失败次数    : 0
自动提交次数        : 1
提交失败次数        : 0
```

- **实际判题正确率**只在平台对每道题给出明确“回答正确/回答错误”时统计；
  只看到总分、部分判题或没有判题结果时显示“无法可靠获取，未统计”；
- **模型自述的置信度/正确率不采用**，也不写入 `data/stats.json`；
- 每次运行有独立 session 记录，累计数据在 `data/stats.json`；
- 需人工确认的题目同时写入 `data/manual_review.jsonl`。

---

## 9. 项目结构

```text
chaoxing-assistant/
├── main.py                  # CLI 入口（v1 + v1.1）
├── browser.py               # Edge 进程 + CDP 连接
├── player.py                # 播放器识别/状态/监控
├── course.py                # 目录/任务点/下一节
├── diagnose.py              # 播放器/目录结构诊断
├── stats.py                 # 统计存储与汇总
├── ai/
│   ├── config.py            # DeepSeek 配置
│   ├── secrets.py           # DPAPI API Key 安全存储
│   ├── deepseek.py          # 官方 Chat Completions 客户端
│   ├── prompts.py           # 第一次分析 / 第二次复核提示词
│   ├── analyzer.py          # 双重检查与人工确认
│   └── commands.py          # CLI：Key、模型、测试、答题、统计、诊断
├── quiz/
│   ├── models.py            # 题目/选项/答案规范化/指纹
│   ├── extractor.py         # 页面题目识别（含 iframe）
│   ├── guard.py             # 非评分练习环境守卫
│   ├── filler.py            # 填写、校验、有界提交、判题读取
│   └── runner.py            # 编排与安全停止
├── config.json
├── requirements.txt
├── 启动.bat / 登录.bat / 安装.bat
├── 配置DeepSeek.bat / AI答题.bat / AI只分析一次.bat / 查看统计.bat / 诊断题目.bat
├── tests/                   # v1 测试 + v1.1 十个测试套件
├── docs/
│   ├── 安装教程.md
│   ├── API配置教程.md
│   ├── AI答题使用说明.md
│   ├── 测试报告-v1.1.md
│   └── 测试报告.md          # v1 原始报告
├── reports/                 # 诊断输出（运行后生成）
└── logs/learning.log        # 运行日志（运行后生成）
```

---

## 10. 测试

```powershell
# v1.1 全部测试（无需真实 Key、无需登录学习通）
python tests\test_ai_secrets.py
python tests\test_deepseek_client.py
python tests\test_ai_analyzer.py
python tests\test_ai_config.py
python tests\test_stats.py
python tests\test_quiz_extractor.py
python tests\test_quiz_guard.py
python tests\test_quiz_filler.py
python tests\test_quiz_runner.py
python tests\test_main_cli.py
python tests\test_cli_ai_quiz.py   # 真实 headless Edge + 模拟 DeepSeek 端到端

# v1 回归
python tests\test_player_mock.py

# v1 真实页面（需先登录并打开视频页）
python tests\test_real_page.py
```

v1.1 测试合计 **330 项断言全部通过**；v1 `test_player_mock.py` 24 项回归通过。
详细结果、测试方法、未覆盖项见 [docs/测试报告-v1.1.md](docs/测试报告-v1.1.md)。

---

## 11. 常见问题

**Q：AI 答题为什么默认不自动填？**
A：自动提交风险高。默认只分析，由你决定是否手动填写；自动作答需要五道锁同时满足，
且只允许非评分练习环境。

**Q：正式考试会不会自动提交？**
A：不会。URL/DOM 命中考试、测验、作业、评分等特征时，工具只分析展示，不点击选项、不提交。

**Q：提交失败了会不会反复提交？**
A：不会。默认 1 次、硬上限 3 次；失败后显示错误并停止，同一页不再提交。

**Q：分析后题目变了会怎样？**
A：题目指纹变化会触发重新识别、重新分析；旧答案不会被套用。

**Q：AI 说“正确率 99%”能信吗？**
A：不能。工具不采用模型自述的正确率/置信度，只以两次独立答案一致 + 复核字段通过作为
“自检通过”，真实正确率只在平台明确判题时统计。

**Q：没有识别到题目？**
A：确认在具体题目页（不是课程目录/视频页）；运行 `--diagnose-quiz` 导出结构；
必要时调整 `quiz.selectors`。

**Q：Key 会不会写进源码或日志？**
A：不会。Key 用 DPAPI 加密保存在 `secrets/`，日志/异常统一脱敏；`config.json` 没有 Key 字段。
不要分享 `secrets/`。

**Q：为什么 v1 的播放功能没有变化？**
A：v1.1 保留了 `browser.py`、`player.py`、`course.py` 的原有逻辑，只新增 `ai/`、`quiz/`、
`stats.py` 与入口参数；v1 回归测试通过。

---

## 12. 已知限制

1. **答题页面未在真实学习通账号实测**：为避免误触评分任务，题目识别只在模拟页
   （经典 `.questionLi`、`.TiMu`）验证；真实页面若结构不同，用 `--diagnose-quiz` 适配。
2. **DeepSeek 未用真实 Key 联调**：测试使用本地模拟服务覆盖协议与错误路径；
   上线前请先 `--ai-test`，并确认模型名/余额。
3. **判题结果依赖页面标记**：只有能明确读到逐题对/错时才统计正确率；
   只显示总分或部分题目时保持 `null`。
4. **自动作答只对配置的练习页生效**：默认白名单为空，因此默认永远不会自动提交。
5. **v1 的限制仍然存在**：课程名识别、下一节“进入后校验”、平台按钮/倍速限制等见
   [docs/测试报告.md](docs/测试报告.md) 与 v1 README 历史说明。
6. **页面结构会变**：学习通改版后需要重新采集选择器；工具不会靠猜测硬编码。

---

## 13. v1 原始备份

按要求保留 v1 原始版本，未修改：

- `backup/v1-原始/chaoxing-assistant/`：v1 源码副本（含 `SHA256SUMS.txt`）；
- `backup/学习通辅助工具-v1-原始备份.zip`：原始 v1 压缩包副本；
- 发布包根目录另附 `v1-原始备份.zip`，解压即可恢复；
- 工作区原有的 `学习通辅助工具-v1.zip` 保持不动。

升级/回滚步骤见 [docs/安装教程.md](docs/安装教程.md) 第 2 节。

---

## 14. 更新日志

### v1.1（2026-11-25）

- 新增 DeepSeek 官方 API 客户端：默认 `deepseek-flash`，支持模型切换、JSON Output、
  临时错误重试、401/402/400 不重试、错误脱敏；
- 新增 API Key 安全存储：Windows DPAPI + 环境变量，Key 不落源码/配置/日志；
- 新增题目识别：单选/多选/判断/填空、跨 iframe、题目指纹；
- 新增 AI 双重检查：第一次独立分析 + 第二次独立复核 + 代码一致性校验 + 人工确认；
- 新增授权练习环境自动作答：五道锁 + 评分任务硬阻断 + 题目变化重分析 + 有界提交；
- 新增统计：题目/分析/自检/人工/真实判题正确率/API 失败/提交失败；
- 新增 CLI：`--ai-set-key`、`--ai-key-status`、`--ai-model`、`--ai-test`、`--ai-quiz`、
  `--ai-once`、`--diagnose-quiz`、`--stats`、`--stats-export`；
- 新增安装/API/使用/测试文档与 330 项自动化测试；
- v1 播放功能与配置保持兼容，`tests/test_player_mock.py` 24 项回归通过。

### v1（2026-11-24）

- 播放器识别、自动播放、状态监控、异常检测、目录/下一节、倍速合规；
- 真实页面测试与 v1 测试报告（见 `docs/测试报告.md`）。

---

## 15. 免责声明

本工具仅供学习辅助与自动化技术研究。使用者应自行遵守所在学校、课程、平台的使用条款；
因违反规定造成的后果由使用者自行承担。作者不对平台判定、成绩、账号状态作任何保证。
