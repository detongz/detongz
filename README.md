# Hi, I'm Detong Zhang (`detongz`)

**10 yrs Engineering · AI FDE** | **Enterprise Knowledge Base · Multi-Model AI Gateway (HopBase) · AIGC Video Workflows**  
Based in **Shenzhen, China** · Full-stack Go · Python · TypeScript/React

I build and ship AI systems directly into production workflows—no waiting on long roadmaps, closed-loop from data plumbing to eval and cost reconciliation.

---

## What I Work On · 核心落地方向

### 1. Enterprise Knowledge Base & AI Assistants · 企业知识库与 AI 助手落地
- Turn messy product/support/ops docs into layered knowledge bases with grounded citations, anti-hallucination guardrails, and fixed regression question sets.
- Build reusable MCP servers and Agent Skills ([`dsh-client-ui-obsidian-memory`](https://github.com/detongz/dsh-client-ui-obsidian-memory), [`oh-my-dsh-weixin-connector`](https://github.com/detongz/oh-my-dsh-weixin-connector), [`convert-markdown-to-docx-or-pdf-agent-skill`](https://github.com/detongz/convert-markdown-to-docx-or-pdf-agent-skill)).
- *Anonymized production practice*: 673-page legacy site migration with mainstream search indexing and a fixed 12-question AI-search citation & wording regression loop.

### 2. Multi-Model AI Gateway (HopBase) & Open-Source Tools · 多模型中转与开源工具
> *Disclosure: I collaborate with HopBase on developer growth and open-source ecosystem tooling. Links with `inv=` below are partner referral links (same pricing for users; I may earn a commission). Free model-access checks cost nothing; minimum single top-up is $10 ($10.67 card preview incl. fee—check your console).*

- **[`video-api-cost-calculator`](https://github.com/detongz/video-api-cost-calculator)** ([Live Web Tool](https://detongz.github.io/video-api-cost-calculator/?utm_source=github&utm_medium=profile&utm_content=readme_calc)) — Token-vs-second video API cost calculator (Seedance, Kling, Wan, MiniMax) with verified Python/cURL snippets.
- **[`video-api-arena`](https://github.com/detongz/video-api-arena)** ([Live Web Tool](https://detongz.github.io/video-api-arena/?utm_source=github&utm_medium=profile&utm_content=readme_arena)) — Blind side-by-side BYOK video API comparison & pricing reference.
- **[`llm-gateway-429-bench`](https://github.com/detongz/llm-gateway-429-bench)** — Zero-dependency CLI to test TTFT, SSE streaming, and HTTP 429 failover across OpenAI/Anthropic-compatible gateways.
- **[`hopbase-api-skill`](https://github.com/detongz/hopbase-api-skill)** — Reusable Agent Skill & free key/model-access verification script for coding agents.
- **Open-Source Ecosystem**: Merged PRs across desktop clients and AI directories, including **[`ThinkInAIXYZ/deepchat#2719`](https://github.com/ThinkInAIXYZ/deepchat/pull/2719)** (6.4k★ native HopBase provider preset), `TensorBlock/awesome-mcp-servers`, `0xsline/awesome-deepseek-harness`, and `Comfy-Org/ComfyUI-Manager`.
- **Direct Sign-In**: [HopBase Console (partner link)](https://api.hop-base.com/login?inv=d8cb8ays&utm_source=github&utm_medium=profile&utm_content=detongz_readme) · [Standard sign-in (no code)](https://api.hop-base.com/login)

### 3. AIGC Video Workflows · AIGC 视频工作流与生成管线
From storyboard script -> model selection -> retry & per-keeper-clip billing math -> multi-language output review, built on the **`infinite-canvas` -> `comfy-gpu-worker` -> `comfy-eval-bench`** triad:

1. **[`infinite-canvas`](https://github.com/detongz/infinite-canvas)**: Visual AI storyboard & video generation workspace (React / TypeScript).
2. **[`comfy-gpu-worker`](https://github.com/detongz/comfy-gpu-worker)**: VRAM-affinity & O(1) LRU LoRA multi-worker GPU scheduler for ComfyUI with idempotency, cancellation, circuit breakers, and Prometheus `/metrics` (Go stdlib).
3. **[`comfy-eval-bench`](https://github.com/detongz/comfy-eval-bench)**: ComfyUI `EvalMetadataLogger` node, fixed-seed batch matrix runner & blind A/B HTML review board (Python 3.8+ stdlib).

- **Hands-on Video Cost & Diffusion Engineering**: Per-usable-clip cost modeling (including completed-but-rejected takes and retry rules for Seedance / Kling / Wan), Character LoRA training, dual-LoRA mask isolation, and fixed-seed OpenPose vs Depth ControlNet evaluation.

#### Architecture & Tooling Previews

**`comfy-gpu-worker` VRAM-Affinity GPU Scheduler Architecture**

![comfy-gpu-worker Architecture](https://raw.githubusercontent.com/detongz/comfy-gpu-worker/main/docs/assets/architecture.svg)

**`comfy-eval-bench` Fixed-Seed Evaluation Pipeline Architecture**

![comfy-eval-bench Pipeline Architecture](https://raw.githubusercontent.com/detongz/comfy-eval-bench/main/docs/assets/pipeline-architecture.svg)

**`comfy-eval-bench` Pairwise Blind Review Board (`--mock` Zero-GPU UI Preview)**

![comfy-eval-bench Blind Review Board --mock zero-GPU UI preview](https://raw.githubusercontent.com/detongz/comfy-eval-bench/main/docs/assets/blind-eval-board-preview.png)

<sub>Rendered from `python3 -m comfy_eval_bench run --mock` + `board` (zero-GPU synthetic `--mock` UI preview; no live GPU benchmark claims).</sub>

### Live Web Directories & Contact
- **[MySkills](https://myskills.info)** · **[ProGeoFDE](https://progeofde.tech)** — Independent AI Skills & technical resource directories
- **Core Stack**: Go · Python · TypeScript/React · ComfyUI/Diffusion/LoRA · vLLM · MCP/Skills · Docker/K8s · PostgreSQL/Redis
- **Collaboration**: Best started with one concrete bottleneck (small pilot + verifiable acceptance). Shenzhen, China · [detongchang@gmail.com](mailto:detongchang@gmail.com)

---

<details>
<summary>Earlier Distributed Systems &amp; Cloud-Native Writings (2021–2022)</summary>

### Cloud-Native Databases, Streaming & Data Infrastructure

- [Apache Open-source Projects in Modern Data Stacks(EN)](https://medium.com/dev-genius/apache-open-source-projects-in-modern-data-stacks-562329260fc), [现代数据堆栈下的 Apache 项目(ZH)](https://mp.weixin.qq.com/s/1S8QL2PFAtFOWL5RG-LLnA)
- [Databend：新一代云原生数仓的架构与展望](https://zhuanlan.zhihu.com/p/422928412)
- [PingCAP王鹏飞：返璞归真？如何架构云原生数据库的新范式？](https://mp.weixin.qq.com/s/n7Tzp8tbrAdyaTwtlNh1Nw)
- [Alluxio在腾讯游戏AI的应用与优化实践](https://mp.weixin.qq.com/s/gGnYZq27R3Kp0idue07yzg)
- [网易数帆云原生日志平台架构实践](https://segmentfault.com/a/1190000041546219)
- [MatrixOne超融合HTAP数据库的存储引擎设计](https://zhuanlan.zhihu.com/p/521350452)
- [MatrixOne系统架构](https://mp.weixin.qq.com/s/rTkJg-nHqJqYtM0M7SKuvQ)
- [SeaTunnel 在唯品会的实践](https://seatunnel.apache.org/zh-CN/user_cases/SeaTunnel%20%E5%9C%A8%E5%94%AF%E5%93%81%E4%BC%9A%E7%9A%84%E5%AE%9E%E8%B7%B5)
- [DolphinScheduler二开实践](https://blog.csdn.net/DolphinScheduler/article/details/125532535)
- [Apache IoTDB——基于开放数据文件格式的时序数据库](https://zhuanlan.zhihu.com/p/538204479)
- [新一代大数据存储Pegasus](https://mp.weixin.qq.com/s/YVR07NoNCuFyHzgWIdWMEQ)
- [快手大数据任务调度系统设计与实践](https://zhuanlan.zhihu.com/p/497401353)
- [如何基于Flink和Iceberg构建云原生数据湖](https://zhuanlan.zhihu.com/p/474390824)
- [Apache Kudu在网易的实践](https://mp.weixin.qq.com/s/mH2bRoMhBYnNHr6gtbxGPA)
- [eBay在多集群环境下如何设计云原生架构](https://mp.weixin.qq.com/s/8QfGb5OgIjO-9vjVCuys8Q)
- [网易数帆DataOps](https://mp.weixin.qq.com/s/nSVG3wt5cWoUcH86-uaV2w)
- [大象时序TimescaleDB在专网领域的应用](https://mp.weixin.qq.com/s/3ylT02XZE0Z_O2ZHnKkPcg)

### Technical Translations (EN to ZH — Go & Kubernetes)

- [从入门到理解 K8s Operator](https://mp.weixin.qq.com/s/V3-fW4iqZBpmIoTvsD9mzg)
- [Go 1.17 正式发布在即，有何提升？](https://mp.weixin.qq.com/s/PuRBwm2VDGblNsNnzXqh8Q)
- [Go语言中的接口暴露](https://mp.weixin.qq.com/s/mdWw0YYEWQH_9uoj_dsSEg)
- [如何使用go自动检查提升代码质量](https://mp.weixin.qq.com/s/LpOZGMPIPTszI1riD_4TFA)
- [Go Module时代项目结构最佳实践](https://mp.weixin.qq.com/s/Yim7rY5KWeQsgqOvDV1muw)
- [使用多容器pod扩展k8s内应用](https://mp.weixin.qq.com/s/YGrERjE8Pfz-eU0AtYNmhw)
- [使用 kube-vip 管理K8S控制面高可用](https://mp.weixin.qq.com/s/bMXWukQ0Cnmz-SW0dRfmnA)
- [快速理解 k8s 命名空间](https://mp.weixin.qq.com/s/M_DeIL16hhM5820VxbGKzA)
- [Golang 1.16 新特性：embed使用教程](https://mp.weixin.qq.com/s/BNtnrLJEV2VEcmtWSPg3ZA)
- [Kubernetes 滚动发布和回滚入门实战](https://mp.weixin.qq.com/s/ZZjK_jPE3eXrQN2f3xM3Cg)
- [使用Golang实现Spark UDF](https://mp.weixin.qq.com/s/EucbYQ6wfLEaCWRmrV62Rw)
- [在生产环境用了一年 k8s 的经验教训](https://mp.weixin.qq.com/s/0OmY51z4MnvXIV-WihVCtg)
- [如何在 Go 中做依赖注入？](https://mp.weixin.qq.com/s/AaeIq0FCJxzZcfb4l3UPng)
- [K8S 集群内 Debug 微服务的最佳实践](https://mp.weixin.qq.com/s/Qn1y4QhAIj4NeXI2LlaYWQ)

</details>
