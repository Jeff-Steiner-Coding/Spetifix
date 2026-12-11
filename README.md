# Spetifix
# Spetifix · 本地 AI 学习台 / A Local AI Study Desk

[中文](#zh) · [English](#en)

<a id="zh"></a>

## 中文

一束只留在自己电脑里的光。

**Spetifix** 是一个本地优先的 AI 学习工具：今日概览、AI 对话、AI 初学者、错题整理、查词句。  

> 首次启动保持空白，不会自动写入示例错题或查词记录；你自己录入的内容不受影响。
所有笔记、图片和复习进度都保存在浏览器的 IndexedDB 里；API 密钥和模型名保存在项目根目录的 `config.local.json`（仅本机，权限 600）。不需要账号，也不上传到任何自建服务器。  
AI 能力由你自己的 OpenAI 兼容 API 密钥提供。


## 快速开始

> 项目文件夹名为 **Spetifix**；IndexedDB 数据库仍沿用旧名 `dengxia-db`，用于保留已有本地数据。

需要 **Python 3.9+**，不需要安装 Node.js、数据库或任何第三方 Python 包。

### macOS（推荐：独立窗口）

双击项目里的 **`Spetifix.app`**。

- 它会在后台启动本地服务，然后打开一个**独立窗口**，不再跳进浏览器。
- 再次双击时，如果服务已经在运行，会直接复用原地址，不会另起一个端口。
- 独立窗口使用 macOS 的 WebKit 存储，和 Safari 的浏览记录/错题数据是分开的；API 配置会从项目根目录的 `config.local.json` 自动读取。
- 想保留旧浏览器里的错题、复习和查词记录：先在旧浏览器「设置 → 导出备份」，再在独立窗口里「设置 → 导入备份」。
- 如果 macOS 提示无法打开，右键 App →「打开」一次即可。
- 想换电脑或移动项目，请把 `Spetifix.app`、`server.py` 和 `assets/` 放在同一个项目文件夹里；也可以设置环境变量 `SPETIFIX_HOME` 指向项目路径。

### 终端

```bash
cd Spetifix
python3 server.py --open
```

macOS 仍保留 `start.command` 作为终端启动的备用方式。

Spetifix 固定使用 `http://127.0.0.1:4173/`。如果这个端口被别的程序占用，程序会明确提示，而不是自动换到 4174、4175——因为浏览器会按“协议 + 域名 + 端口”分别保存学习数据，换端口会让你看起来像丢失了错题和查询记录。API 密钥现在保存在项目文件里，不受端口影响。

学习数据不会随服务停止而消失。API 设置也会写入项目根目录的 `config.local.json`，重启服务或浏览器后仍会保留。

## 从 GitHub 克隆

仓库只包含程序源码、默认可用的空配置示例和截图，**不包含你的 `config.local.json`**，也不会包含任何 API 密钥。

```bash
git clone <你的仓库地址> Spetifix
cd Spetifix
open Spetifix.app          # macOS 独立窗口
# 或者
python3 server.py --open   # 用浏览器打开
```

> 推荐用 GitHub Desktop 或命令行上传/克隆，以保留 `Spetifix.app` 的可执行权限。通过网页拖拽上传时，可执行位可能丢失；如果下载后 App 无法启动，执行 `chmod +x Spetifix.app/Contents/MacOS/Spetifix start.command`。
>
> 当前 `Spetifix.app` 是 Apple Silicon 构建；Intel Mac 可用 `python3 server.py --open` 运行。

首次保存 API 设置后，程序会在项目根目录生成 `config.local.json`（权限 600）。这个文件已在 `.gitignore` 中，提交前请确认：

```bash
git status --ignored | grep config.local.json
```

不要执行 `git add -f config.local.json`。如果只是想参考格式，可以复制 `config.example.json`，再填入自己的地址、模型和密钥；不要提交填好的版本。

### API 设置保存在哪里

第一次在设置里点「保存设置」时，Spetifix 会在项目根目录生成：

```text
config.local.json
```

文件按**模型**保存：每个模型有自己的 API 地址、密钥、模型 ID 和可选视觉模型 ID；`active` 记录当前用哪个模型。同一个厂商可以添加多个模型。它有三个限制：

- 权限固定为 `600`（只有当前用户可读写），并已加入 `.gitignore`。
- 明文保存，不会自动加密；不要把项目文件夹或这个文件上传网盘、发给别人或提交到仓库。
- 不参与「导出备份」，也不会被打进分发包。换电脑时需要重新填写密钥。

浏览器的 IndexedDB 里也会缓存一份设置供界面使用；如果 `config.local.json` 里有当前模型，启动时以文件为准。删掉文件后，下一次在设置里保存会重新生成。

## 功能

### 今日

一页看完今天要做什么：到期错题、今日已复习、已掌握数量、连续学习天数、近七天活动、最近收录和最近查过。

首页不放对话窗口，AI 对话从左侧栏的「新建对话」或「对话记录」进入独立页面。

### AI 对话

- 左侧边栏的「新建对话」会创建并进入独立对话页；已有对话从下方「对话记录」切换，左侧导航和顶部栏一直保留。
- 可以随时问题目、拆句子，或复盘自己卡住的那一步。
- 支持多轮上下文、快捷提问、复制回复和一键清空；按 Enter 发送，Shift + Enter 换行。
- 回答在后台继续：发完消息切换页面不会中断，回来时还在等待或直接看到结果。
- AI 默认先问你的思路、一次给一步提示，不直接甩完整答案；只聊学习，非学习请求会简短拒绝。
- 默认只显示最终结论，不展示模型返回的思考过程。
- 回答以 **SSE 流式**逐字返回；生成过程中可以点「停止生成」中断这次请求，已经显示的内容会保留，也可以重新生成。
- 输入框左侧的圆形「+」按钮上传图片；最多 3 张，图片在本机压缩后随消息存入 IndexedDB，并使用设置里的视觉模型。 聊天图片只保留最近 3 条消息，避免 IndexedDB 无限增长；错题原图单独存放。
- 发送框上下排布：上方输入；左下是图片按钮和模型选择；右下是联网、清空和发送。当前为深绿暗色外观。
- 如果模型只返回思考过程、没有结论，会自动再询问一次最终答案；仍失败会明确报错。
- 智谱模型可以使用右上角「联网」开关（默认开启，偏好记在本机）。它复用当前的智谱 API Key 调用联网搜索，把网页摘要交给模型并在回答下列出来源；正文不显示 `[1]` 这类编号，不会额外要求搜索 API Key。
- 联网搜索只对智谱模型开放；换到其他模型时开关会禁用。关闭后恢复纯模型回答，问题和回答仍只保存在本机。
- 智谱 GLM-5.3 系列强制思考，会自动使用低推理强度；其他推理模型若只返回思考过程，会自动扩大预算重试，仍为空则明确报错而不是把思考当答案。
- 回答中的 Markdown 标题、列表、粗体和 LaTeX 数学公式会在本地渲染；分数、上下标、根号、集合符号等常见写法都能直接看清。
- 对话只写入本机 IndexedDB，刷新或重新打开后仍在。
- 左侧「对话」列表支持新建对话；每条对话可以重命名或删除。对话内容和标题都保存在本机。
- 未接入 API 时面板会保留并展示历史，但新消息需要先在设置里接入模型。


### AI 初学者

- 新标签页「AI 初学者」里，AI 叫「小初」，由你来当老师。
- 你讲一段知识，小初用自己的话复述、追问；听懂的内容会整理成一张知识卡，存进右侧知识库。
- 之后你问它问题，它只允许用知识库里的卡片回答；没有学过的内容会直接说“还没学过”，不会偷偷联网补课。
- 卡片可以逐条删除，也可以清空；知识库最多保留 120 个知识点，重复主题会合并更新。
- 点「测评小初」会从最近 4 个知识点里抽题，让它作答，再用本地算法按关键点覆盖、复述完整度、主题匹配和语义相似度打分；**100 分制，75 分才算掌握，100 分要求几乎无遗漏**。
- 测评报告给出掌握度、已掌握/薄弱/没学会的知识点和下一步建议。它是学习反馈，不是正式考试，也不代表模型真实智力。
- 桌面端整页压在一屏内：左侧对话、右侧知识库和报告，报告过长时只在报告卡片内部滚动，页面本身不出现页面滚动条。
- 没有接入 API 时，小初仍能用本地规则接收课程并生成覆盖度报告；接入模型后，讲解和测评更自然。
- 小初的对话、知识库和报告只写入本机 IndexedDB；使用模型时，相关卡片和对话会通过本机代理发给当前模型。

### 错题本

- 上传作业、试卷、板书照片，或直接粘贴/手写题目。
- 点「识别并填写」，让视觉模型自动分学科、抄题干、写答案与解析、提知识点和标签。
- 图片在本机压缩后存入 IndexedDB；可多图、可预览、可移除。
- 每道题有独立的复习安排：忘了 / 有点难 / 记得 / 很熟，按 SM-2 简化算法安排下一次复习。
- 支持搜索、按学科筛选、按状态和到期时间排序，以及网格/列表两种视图。


### 查词句

- 输入中文或英文，自动识别语言和查询类型；中文词/短语会先做本地中英反查，中文句子则交给 AI 翻译。
- **先查本地**：四本内置词库中的词条会直接返回核心释义，不消耗 API，也不需要密钥；会顺手识别 studies、running 这类常见词形变化。中文词条也会在词库释义里反查英文对应词。
- **字母表也能查**：A–Z 任意单字母会返回字母名称、读音、字母表序号和常见含义（如 A 级、音乐音名、化学元素符号）。
- **整句默认交给 AI**：接入模型后，完整句子直接请求 AI 翻译、结构拆解和语法说明，不再先用本地规则硬译；结果标注「SENTENCE」。
- **本地语法只是兜底**：没有接入 API 时，句子才退回本地规则翻译，并标注「LOCAL · 规则翻译」；覆盖常见时态、否定、疑问、被动、比较、there be、形式主语、祈使及位置/时间状语等。
- 英文单词和短语仍先查本地；本地未收录的单个词、以及没有本地匹配的中文词句，接入模型后会自动 AI 查询/翻译。
- 单词结果含音标、释义、例句、搭配、近义词和记忆提示；句子结果含翻译、结构、意群、语法点、关键词和语气。
- 查询历史保存在本机；查词句只负责查，不再提供记忆训练。
- 查询中的请求会继续跑，切换页面再回来仍在；完成后的结果会保留在当前页面状态里。
- 查过的单词可以点「存入词库」，以后会优先从「我的词库」返回，不会再次请求 API。
- 未接入 API 时，本地词条、字母和句子规则翻译仍可查；未收录的单个词会提示先接入模型。


#### 本地词库

查词句自带四本离线词库，只用于查询，不提供记忆训练：

| 词库 | 词数 | 说明 |
| --- | ---: | --- |
| 高考新课标 | 3,854 | 高中课标 3500 词，覆盖阅读、完形与写作 |
| 大学英语四级 | 2,605 | 四级核心词汇 |
| 大学英语六级 | 2,342 | 六级核心词汇 |
| 托福核心 | 3,550 | 张红岩托福核心，学术阅读与听力高频词 |

词库 JSON 随项目离线存放在 `assets/data/wordbooks/`，查词时按需加载，不会联网下载。

「我的词库」只保存你在查词结果里收藏的词条，保存在浏览器 IndexedDB 中；查询时优先于内置词库。收藏词条会随「导出备份」一起保存。

此外内置 A–Z 26 个字母条目，单字母查询会给出字母名称、音标、序号与常见含义。

词库数据来自 [qwerty-learner](https://github.com/RealKai42/qwerty-learner)（MIT License），托福词表采用其中的张红岩核心词表。释义仅供本地个人学习使用；如需公开再分发，请先确认词表与释义的授权，或替换为你自己的数据。

### 设置与数据

- 可以添加任意 OpenAI 兼容模型；同一个厂商可以添加多个模型（每个模型独立地址、Key 和模型 ID）。
- 每个模型填写模型 ID；图片识别可另填视觉模型 ID，留空则复用模型 ID。
- 导出 JSON 备份（默认不包含 API 密钥），导入时按 id 合并。


---

愿每次坐下，都能把没弄懂的地方，慢慢弄懂。

---

<a id="en"></a>

## English

A small light that stays on your own computer.

**Spetifix** is a local-first AI study tool: a daily overview, AI chat, an AI beginner you teach, a mistake notebook, and a lookup desk.

> On first launch, Spetifix starts empty. It does not seed sample mistakes or lookup history; your own data is untouched.
>
> Notes, images, review progress, chats, and the AI beginner's knowledge base live in IndexedDB in the browser/app. API keys and model names live in `config.local.json` at the project root (local only, mode 600). There is no account and no self-hosted cloud. AI features use your own OpenAI-compatible API key.


## Quick Start

> The project folder is named **Spetifix**. The IndexedDB database keeps its historical name `dengxia-db` so existing local data survives.

Requirements: **Python 3.9+**. No Node.js, database, or third-party Python package is required.

### macOS (recommended: a real app window)

Double-click **`Spetifix.app`** in the project folder.

- It starts the local server in the background and opens a standalone macOS window, not a browser tab.
- If the server is already running, opening it again reuses the same address instead of starting another port.
- The app window uses WebKit storage that is separate from Safari. Your API configuration is read from `config.local.json` at the project root.
- To keep old mistakes, reviews, and lookup history from Safari: use **Settings → Export backup** in Safari, then **Settings → Import backup** in the app.
- If macOS refuses to open the app, right-click it and choose **Open** once.
- To move the project, keep `Spetifix.app`, `server.py`, and `assets/` together. You can also set `SPETIFIX_HOME` to the project path.

### Terminal

```bash
cd Spetifix
python3 server.py --open
```

`start.command` is still available as a terminal fallback on macOS.

Spetifix always uses `http://127.0.0.1:4173/`. If that port is occupied, it reports a clear error instead of silently switching to 4174/4175, because browser storage is scoped to protocol + host + port; changing ports would look like lost data. The API key file is independent of the port.

Stopping the server does not delete study data. API settings are written to `config.local.json` and survive restarts.

## Clone from GitHub

This repository contains source code, a key-free example config, and screenshots. It does **not** contain your `config.local.json` or any API key.

```bash
git clone <your-repo-url> Spetifix
cd Spetifix
open Spetifix.app          # macOS standalone window
# or
python3 server.py --open   # browser mode
```

> Prefer GitHub Desktop or the command line so the executable bits on `Spetifix.app` are preserved. A web drag-and-drop upload may lose them; if the downloaded app will not launch, run `chmod +x Spetifix.app/Contents/MacOS/Spetifix start.command`.
>
> The bundled `Spetifix.app` is an Apple Silicon build. On Intel Macs, use `python3 server.py --open`.

After you save API settings for the first time, Spetifix creates `config.local.json` at the project root (mode 600). It is already listed in `.gitignore`. Before committing, check:

```bash
git status --ignored | grep config.local.json
```

Never run `git add -f config.local.json`. To see the format without exposing a key, copy `config.example.json` and fill in your own endpoint, models, and key locally — never commit the filled file.

### Where API settings are stored

The first time you click **Save settings**, Spetifix creates:

```text
config.local.json
```

It stores one entry per model: base URL, API key, model ID, optional vision model ID, plus the active model id. Multiple models can share a vendor. Important properties:

- File mode is `600` (current user only) and the file is gitignored.
- It is **plain text**, not encrypted. Do not sync it to cloud storage, send it to anyone, or commit it.
- It is omitted from JSON backups and distribution zips. You must re-enter keys on a new machine.
- IndexedDB also caches a copy for the UI; on startup the file wins when it contains the active model. Deleting the file is safe — the next save recreates it.

## Features

### Today

One screen for the day: due mistakes, reviews completed today, mastered items, study streak, seven-day activity, recent mistakes, and recent lookups.

There is no chat box on the home page. AI chat lives in its own page, opened from **New chat** or the **Conversations** list in the sidebar.

### AI Chat

- A full page with the sidebar and topbar always visible. **New chat** creates and opens a conversation; existing conversations switch from the list below the nav. It is not a modal and has no close button.
- Ask questions, break down sentences, or revisit the step where you got stuck.
- Multi-turn context, copy, clear conversation. Enter sends; Shift+Enter adds a newline.
- Answers keep running in the background when you switch pages; returning shows the waiting state or the finished answer.
- The AI is Socratic by default: it asks for your reasoning first and gives one hint at a time. It refuses non-study requests briefly.
- Only the final answer is shown; model reasoning is never displayed.
- **Stop generation** aborts the current request. Answers stream token by token; stopping keeps the partial answer and you can regenerate.
- The **Image** button accepts up to 3 images at once. Images are compressed locally, stored with the message in IndexedDB, and sent to the configured vision model. Chat images are retained only for the latest 3 messages to keep IndexedDB bounded; mistake originals are stored separately.
- If a model returns only reasoning with no final answer, Spetifix retries once with a larger output budget. If it still fails, you get a clear error instead of reasoning being presented as the answer.
- For Zhipu models, the **Web** toggle (on by default, remembered locally) calls Zhipu's native web search with the same API key, adds source snippets to the prompt, and lists sources under the answer. No extra search API key is needed. Inline `[1]`-style citation markers are stripped; legal intervals such as `[0,1]` are preserved.
- Web search is Zhipu-only. Other models disable the toggle. With search off, chat is pure model output and still stays local.
- GLM-5.3 models use forced thinking; Spetifix automatically uses low reasoning effort. Other reasoning models get an enlarged retry budget if content is empty.
- Markdown headings, lists, bold, code, and common LaTeX math (fractions, superscripts, roots, set symbols, Greek letters) render locally.
- Chat history is stored in IndexedDB and survives refresh/reopen.
- The sidebar **Conversations** list supports new chats; each chat can be renamed or deleted. Titles and messages stay on this device.
- Without an API key, the page still shows history but new messages require configuring a model.


### AI Beginner

- A dedicated **AI Beginner** tab: the AI is a student named **小初** (Xiao Chu), and you are the teacher.
- Explain a topic; 小初 restates it in its own words and asks a follow-up. What it understands becomes a knowledge card in the right-hand knowledge base.
- Later questions are answered **only from those cards**. If something was never taught, it says so instead of quietly looking it up.
- Cards can be deleted individually or cleared. The knowledge base keeps up to 120 topics and merges cards with the same normalized topic.
- **Assess 小初** samples up to 4 recent cards, asks 小初 to answer, and scores the answer locally on key-point coverage, completeness, topic match, and semantic similarity. It is a 100-point scale: **75+ counts as mastered**; 100 requires a near-complete answer.
- The report lists mastery, mastered/weak/missing topics, and next-step suggestions. It is learning feedback, not a formal exam or a claim about the model's real intelligence.
- On desktop the page fits one screen: chat on the left, knowledge base and report on the right. Only the report card scrolls internally.
- Without an API key, 小初 still accepts lessons and produces a coverage-only report using local rules. With a model, teaching and assessment are more natural.
- Beginner chat, knowledge cards, and reports are stored locally in IndexedDB. When a model is used, the relevant cards and messages pass through the local proxy to your current model.

### Mistake Notebook

- Upload photos of homework, tests, or blackboards, or paste/type a question.
- **Recognize and fill** asks the vision model to infer the subject, transcribe the question, write an answer and analysis, and suggest topics/tags.
- Images are compressed locally, stored in IndexedDB, and can be previewed or removed.
- Each question has its own schedule: Forgot / Hard / Good / Easy, using a simplified SM-2 algorithm.
- Search, filter by subject, sort by status/due date, and switch between grid and list views.


### Lookup

- Type Chinese or English; Spetifix detects the language and treats it as a word, phrase, or sentence. Chinese words and phrases are reverse-searched in the local dictionaries first; Chinese sentences go to AI translation.
- **Local first for words**: entries in the four offline dictionaries return core meanings without an API call or key. Common inflections such as `studies` and `running` are recognized.
- **Letters work too**: A–Z returns the letter name, pronunciation, alphabet position, and common meanings (grade A, musical note, chemical symbol, etc.).
- **Sentences go to AI by default**: with a model configured, full sentences are sent to AI for translation, structure, and grammar notes, labeled `SENTENCE`.
- **Local grammar is the fallback**: without an API key, sentences fall back to local rules, labeled `LOCAL · Rule translation`. It covers common tenses, negation, questions, passive voice, comparisons, `there be`, formal subjects, imperatives, and place/time adverbials.
- Unknown single words and Chinese queries without a local match automatically use AI when a model is configured, labeled `AI lookup` / `AI translation`.
- Word results include phonetics, meanings, examples, collocations, synonyms, and memory hints. Sentence results include translation, structure, chunks, grammar, keywords, and tone.
- Lookup history stays local. This page is for looking things up; it no longer provides vocabulary drilling.
- In-flight lookups continue when you switch pages and are still there when you return.
- **Save to my dictionary** makes the word return from *My dictionary* first and avoids repeated API calls.
- Without an API key, local entries, letters, and rule-based sentence translation still work; unknown words prompt you to connect a model.


#### Offline dictionaries

Four dictionaries ship with the app. They are for lookup only, not memorization drills:

| Dictionary | Entries | Notes |
| --- | ---: | --- |
| Gaokao New Curriculum | 3,854 | High-school 3,500-word list plus reading/cloze/writing coverage |
| CET-4 | 2,605 | Core College English Test Band 4 vocabulary |
| CET-6 | 2,342 | Core CET-6 vocabulary |
| TOEFL Core | 3,550 | Zhang Hongyan TOEFL core, academic reading/listening frequency |

The JSON files live in `assets/data/wordbooks/` and load on demand; nothing is downloaded at runtime.

*My dictionary* stores only words you explicitly save and takes priority over the bundled dictionaries. Saved words are included in JSON export/backup.

There are also 26 A–Z letter entries.

Dictionary data comes from [qwerty-learner](https://github.com/RealKai42/qwerty-learner) (MIT License). The TOEFL list uses its Zhang Hongyan core list. Definitions are for personal local study. Before redistributing, verify the dictionary/definition licenses or replace them with your own data.

### Settings and Data

- Supports OpenAI, DeepSeek, Alibaba DashScope, Zhipu GLM, Kimi/Moonshot, SiliconFlow, and any OpenAI-compatible endpoint.
- Configure text and vision models separately; image recognition uses the vision model.
- Export a JSON backup (API keys are not included by default). Import merges by record id.
- Storage usage, persistent-storage request, and backup import/export are on the same page.


---

May every sitting end with one more thing understood.
