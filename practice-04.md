# 实践课 4：Pi Agent 的模型调用与运行流程

- 姓名：马轩
- 班级：软件一班
- 学号：202430224041
- 小组组织：RoxyOS-i
- 小组仓库：https://github.com/RoxyOS-i/pi-hunnu-2026
- 个人报告仓库：https://github.com/RoxyMax1173/pi-agent-assignment-04

## 一、源码修改

修改文件：

```text
packages/agent/src/agent-loop.ts
```

### 1. 模型调用前日志

在 `streamFunction(...)` 前新增：

```ts
console.error("[P4] Agent 即将请求模型");
const response = await streamFunction(config.model, llmContext, {
```

实际位置为第 413 行，截图同时显示文件名、行号、日志和 `await streamFunction(...)`。

![S1 agent-loop.ts 模型调用日志](images/S1-model-log.png)

### 2. 工具结果加入上下文日志

在 `currentContext.messages.push(result);` 下方新增：

```ts
for (const result of toolResults) {
	currentContext.messages.push(result);
	console.error("[P4] 工具结果已加入上下文");
	newMessages.push(result);
}
```

实际位置为第 285 行，日志位于 `for` 循环内。

![S2 agent-loop.ts 工具结果日志](images/S2-tool-log.png)

## 二、重新编译与启动

### 1. 重新构建

在仓库根目录执行：

```powershell
npm run build
```

构建成功：

```text
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
```

退出码：

```text
PS> $LASTEXITCODE
0
```

![S3 npm run build 和退出码](images/S3-build.png)

### 2. 启动编译产物

```powershell
node .\packages\coding-agent\dist\cli.js
```

编译后的 CLI 正常打开 Pi 交互界面，版本显示 `v1.5.2`。

![S4 编译产物启动 Pi](images/S4-cli-start.png)

## 三、两次会话对比

### 会话 A：直接问答

在项目根目录执行：

```powershell
node .\packages\coding-agent\dist\cli.js --provider deepseek --model deepseek-flash --print --no-tools "请直接用一句话解释什么是 Git 分支。"
```

实际日志：

```text
[P4] Agent 即将请求模型
Git 分支是一个指向某次提交的可移动指针，让你可以从这条提交线分出去独立开发，而不影响主线。
```

记录：

- 输入：请直接用一句话解释什么是 Git 分支。
- 是否调用工具：没有。
- `[P4] Agent 即将请求模型`：1 次。
- `[P4] 工具结果已加入上下文`：0 次。
- 模型调用轮数：1 轮。
- 最终回复：Git 分支是一个指向某次提交的可移动指针，让你可以从这条提交线分出去独立开发，而不影响主线。
- 退出码：0。

![S5 会话 A 直接问答](images/S5-session-a.png)

### 会话 B：读取文件

项目根目录的 `practice4.txt` 内容：

```text
P4-MAXUAN-2026
```

执行：

```powershell
node .\packages\coding-agent\dist\cli.js --provider deepseek --model deepseek-flash --print --tools read "请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。"
```

实际日志顺序：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

文件读取结果：

```text
`E:/Pi-Agent/pi-hunnu-2026/practice4.txt` 的内容为：

P4-MAXUAN-2026
```

最终回复：

```text
实验代号：**P4-MAXUAN-2026**

注：文件开头带有一个 UTF-8 BOM 字符，正文只有这一行。
```

记录：

- 输入：请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
- 是否调用工具：调用了 `read` 工具。
- `[P4] Agent 即将请求模型`：2 次。
- `[P4] 工具结果已加入上下文`：1 次。
- 模型调用轮数：2 轮。
- 实际读取文件的是 `read` 工具，不是远程模型本身。
- 第二次模型请求比第一次多带了 `read` 工具返回的文件内容，所以模型能看到实验代号并回答。
- 退出码：0。

![S6 会话 B 读取文件](images/S6-session-b.png)

## 四、运行流程

```mermaid
flowchart LR
    U[用户输入] --> CA[coding-agent CLI]
    CA --> AG[agent loop]
    AG -->|第一次模型请求| AI[ai provider]
    AI --> RM[远程模型服务]
    RM -->|返回 tool call: read| AG
    AG --> T[read 工具]
    T --> F[practice4.txt]
    F --> T
    T -->|工具结果写入 currentContext| AG
    AG -->|第二次模型请求，携带工具结果| AI
    AI --> RM
    RM -->|返回最终回答| AG
    AG --> CA
    CA --> U2[终端显示回复]
```

### 两次运行的区别

会话 A 只发生了一次：

```text
Agent 请求模型
→ 模型直接回答
```

没有工具调用，所以没有“工具结果已加入上下文”。

会话 B 发生了两次模型请求：

```text
Agent 请求模型
→ 模型要求调用 read
→ read 工具读取 practice4.txt
→ 工具结果加入 currentContext
→ Agent 再次请求模型
→ 模型读取上下文中的文件内容并回答
```

关键点：

- 真正读取文件的是 `read` 工具，不是远程模型。
- 模型只负责生成“调用 read”的工具请求。
- 工具结果由 `agent` 写回上下文。
- 第二次请求模型时，上下文比第一次多了工具结果。
- `coding-agent` 负责 CLI 和工具执行，`agent` 负责循环，`ai` 负责模型接入，远程模型服务负责生成回复。

## 五、结论

- 两处日志均插入成功，并重新编译。
- 直接问答只触发一次模型请求，不调用工具。
- 读取文件触发一次工具调用，共两次模型请求。
- 工具结果进入下一轮模型上下文，模型才能看到 `P4-MAXUAN-2026`。

## 六、提交信息

- 小组仓库：https://github.com/RoxyOS-i/pi-hunnu-2026
- 个人报告仓库：https://github.com/RoxyMax1173/pi-agent-assignment-04
- 课程 Issue：https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/522

