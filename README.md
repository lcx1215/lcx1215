# Chengxu Liu

做 AI 系统和研究工具。关注本地模型、可靠工作流、长期积累——更关心"它真的跑起来了吗"，
而不是"它看起来能跑"。

## 主要作品

### [LCX Agent](https://github.com/lcx1215/lcx-s-agent) · TypeScript

一台常驻在单机上的个人 AI 研究操作系统。核心不是"能跑一次"，而是**跑着的循环静默失效时怎么办**：
每一层都留持久收据，每个结论都要通过一个不依赖产生它的那段代码的检查。

- 常驻进程（launchd）而非一次性脚本：`serve` 与金融 `scheduler` 持续存活，由 scheduler
  独占日/夜周期、持仓账本、对账与唯一的执行闸。
- 层与层之间是证据门：测试通过不等于业务结果，存下资料不等于学会能力，收据不等于模型吸收。
  这些区分写在代码里，不写在文档里。
- 唯一执行场所、唯一授权路径：paper 授权永不外溢为 live；live 需按场所/标的/规模/运行单独授权。
- 前端不是系统本体：交互界面通过只读 + 受门编辑的 MCP 桥接入，桥里有一个只读
  `business_status`，agent 必须先看到真实权益、持仓与成交，才能声称进展。

仓库自带可跑的检查，而不是只描述能力：

```bash
npm run -s lcx:portal:capability-benchmark   # 13 条断言，驱动真实工具路径
node --import tsx scripts/operator/lcx-agent-eval.ts --suite portal-discipline-v1 \
  --judge-command "node ops/probes/rubric-judge-deepseek.mjs"
node --import tsx scripts/operator/lcx-finance-resident-status.ts --json
```

### [Market Narrative Radar](https://github.com/lcx1215/market-narrative-radar) · Python / HTML

读取公开市场语言——监管申报、政策更新、央行措辞、研究笔记、新闻——把当前来源集
整理成一份简短的、有出处的简报。起源于 NYU *Text as Data* 课程项目。

边界写得很清楚：**它不是交易系统**，不预测价格、不推荐交易。它只回答"公开来源在说什么、
语气在哪里转向、哪些段落支撑这个判断"。

### [Codex Agent Lab](https://github.com/lcx1215/codex-agent-lab) · Python

原生 Codex 与 Claude Code 的轻量本地入口。只做三件事：打开或复用正确的 cmux 工作目录、
显示当前项目与 Git 状态、检查原生客户端是否被覆盖或拖慢。

它刻意**不管理**认证、模型、Provider、记忆、插件、会话或 Agent——也不要求任何客户端 API Key。

## 可以直接打开的活证据

**[LCX Agent 公开账本 →](https://37n90lk8w51noqtuzzo.traesite.cn)**

运行中的模拟盘只读投影：权益曲线、日/夜周期状态、当前持仓、最近成交、对账状态、
已平仓盈亏、在跑的规则。单向——浏览器只能读，写不回去。

本地系统不开任何入站端口；投影走白名单（账户 ID、密钥、内部推理、本地路径一律拒绝），
出站 HMAC-SHA256 签名，云端校验防重放。云缓存为空时返回 `503 initializing`，
不会把旧快照冒充实时数据。

## 在做的事

AI 系统与工作流工具；本地模型与评估；有证据支撑的研究实践。

<p align="center">
  <img
    src="https://raw.githubusercontent.com/lcx1215/lcx-s-agent/main/docs/assets/lcx-agent-daily-progress-wave.svg"
    alt="LCX Agent 能力看板"
    width="900"
  />
</p>
