# Hi, I'm Detong Zhang (`detongz`)

**AI Generation Pipeline & Agent Runtime Engineer** · Based in **Shenzhen, China**

Building production AI visual workflows, multi-agent runtimes, and high-throughput backend systems (~10 years of engineering experience across Go, Python, and TypeScript/React).

---

## Live AIGC Pipeline Showcase

Real multi-reference dual-character locking (`Qwen-Image 2.1` int8, `15.4–32.1s/frame`, `18,920–21,560 MiB` peak VRAM), iterative Round 1 -> Round 2 visual QA (`FLIP_DUO_INPLACE` pose lock), and `Wan 2.2 I2V` continuous motion comparison — documented in **[`comfy-eval-bench` Case Study](https://github.com/detongz/comfy-eval-bench/blob/main/docs/case-study-multi-ref-and-wan22.md)**.

| Canonical Dual-Character 120 BPM Loop | 2-Beat Pose-Locked Sway vs. `Wan 2.2 I2V` (5s) |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/detongz/comfy-eval-bench/main/docs/showcase/ai-mascot-sway/duo-canonical-sway.gif" alt="Dual-character canonical 120 BPM sway loop" width="240" /> | <img src="https://raw.githubusercontent.com/detongz/comfy-eval-bench/main/docs/showcase/ai-mascot-sway/wan22-i2v-comparison.jpg" alt="2-beat sway vs Wan 2.2 I2V 5-second comparison" width="460" /> |

<sub>Showcase character designs © ZipZipPipe, CC BY-NC-SA 4.0 non-commercial.</sub>

---

## Focus Areas & Featured Work

### 1. AI Generation Pipeline Triad · AI 生成管线三件套
End-to-end visual generation stack: **`infinite-canvas` (Storyboard UI)** -> **`comfy-gpu-worker` (VRAM-Affinity GPU Scheduler)** -> **`comfy-eval-bench` (Fixed-Seed Eval & Blind Review)**.

1. **[`infinite-canvas`](https://github.com/detongz/infinite-canvas)** — Visual AI storyboard & video generation workspace (React / TypeScript).
2. **[`comfy-gpu-worker`](https://github.com/detongz/comfy-gpu-worker)** — VRAM-affinity & O(1) LRU LoRA multi-worker GPU scheduler for ComfyUI with idempotency, cooperative cancellation, circuit breakers, and zero-dependency Prometheus `/metrics` (Go 1.20 stdlib).
3. **[`comfy-eval-bench`](https://github.com/detongz/comfy-eval-bench)** — ComfyUI `EvalMetadataLogger` node, fixed-seed batch matrix runner & self-contained blind A/B HTML review board for LoRA & ControlNet regression testing (Python 3.8+ stdlib).

- **Hands-on Diffusion Engineering**: Character LoRA training on datacenter NVIDIA GPUs, dual-character dual-LoRA ComfyUI workflows with decoupled Model/CLIP weights and regional mask isolation, fixed-seed OpenPose vs Depth ControlNet evaluation, and review-checkpoint storyboard production pipelines.

### 2. AI Agent Runtime & LLM Infrastructure · Agent 运行时与模型网关
- **[`llm-gateway-429-bench`](https://github.com/detongz/llm-gateway-429-bench)** — Zero-dependency CLI to verify LLM gateway TTFT, SSE streaming, HTTP 429 failover behavior, and multi-model agent configurations.
- **[`convert-markdown-to-docx-or-pdf-agent-skill`](https://github.com/detongz/convert-markdown-to-docx-or-pdf-agent-skill)** — Reusable Agent Skill for document conversion pipelines.
- **MCP & Agent Ecosystem**: Production model gateways (One API / New API routing, metering, quotas, and call-chain tracing), asynchronous task lifecycles (timeouts, cancellation, retries, idempotency), Langfuse regression evaluation, and MCP / Skills tooling ([`dsh-client-ui-obsidian-memory`](https://github.com/detongz/dsh-client-ui-obsidian-memory), [`oh-my-dsh-weixin-connector`](https://github.com/detongz/oh-my-dsh-weixin-connector)).

### 3. Live Web Products · 在线独立产品
- **[MySkills](https://myskills.info)** — Curated AI Skills & productivity tools directory (including document & workflow utilities).
- **[ProGeoFDE](https://progeofde.tech)** — Independent technical tools & resource directory.

### 4. Core Stack & Location
- **Languages & Frameworks**: Go · Python · TypeScript / React
- **AI & Generation**: ComfyUI · Diffusion / LoRA / ControlNet · vLLM · Agent Runtimes & MCP/Skills · Langfuse
- **Infrastructure**: Docker · Kubernetes · PostgreSQL / MySQL / Redis · High-Throughput Gateways & Distributed Log Pipelines
- **Location**: Shenzhen, China · Contact: [detongchang@gmail.com](mailto:detongchang@gmail.com)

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
