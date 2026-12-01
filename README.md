<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,100:161B22&height=170&section=header&text=Shashank%20Ramireddy&fontSize=46&fontColor=E6EDF3&fontAlignY=42&desc=Computer%20Science%20%40%20Georgia%20Tech&descSize=16&descAlignY=68&descColor=8B949E&animation=fadeIn" alt="Shashank Ramireddy, Computer Science at Georgia Tech" width="100%"/>
</p>

<p align="center">
  <a href="https://sramireddy2.github.io">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1200&color=39D353&center=true&vCenter=true&width=640&lines=%24+reinforcement+learning+research+%40+GT+PAIR+Lab;%24+ml+infrastructure+on+kubernetes+and+ray;%24+distributed%2C+real-time+data+systems;%24+backends+with+queues%2C+caches+and+tests" alt="Reinforcement learning, ML infrastructure, distributed systems, backend engineering"/>
  </a>
</p>

<p align="center">
  <a href="https://sramireddy2.github.io"><img src="https://img.shields.io/badge/Website-sramireddy2.github.io-161B22?style=for-the-badge&logo=googlechrome&labelColor=0D1117&logoColor=39D353" alt="Website"/></a>
  <a href="https://www.linkedin.com/in/shashankramireddy/"><img src="https://img.shields.io/badge/in-LinkedIn-161B22?style=for-the-badge&labelColor=0D1117&logoColor=39D353" alt="LinkedIn"/></a>
  <a href="mailto:sramireddy7@gatech.edu"><img src="https://img.shields.io/badge/Email-sramireddy7%40gatech.edu-161B22?style=for-the-badge&logo=gmail&labelColor=0D1117&logoColor=39D353" alt="Email"/></a>
</p>

## 👋 Hi, I'm Shashank

I'm a Computer Science student at Georgia Tech. I like the systems underneath machine learning: the clusters, queues and schedulers that let models train, scale and serve.

- 🔬 **Now:** Student Researcher at Georgia Tech's PAIR Lab, working on World Models
- 🎓 **B.S. Computer Science**, Georgia Tech

## 🎯 What I work on

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 Reinforcement Learning</h3>
      Research at GT's PAIR Lab on how agents learn from interaction, plus open-source work on PyTorch's RL library (<a href="https://github.com/pytorch/rl/pull/4679">TorchRL</a>).
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ ML Infrastructure</h3>
      Kubernetes operators for distributed ML (<a href="https://github.com/kuberay-project/kuberay/pull/5448">KubeRay</a>), and AI agents that change infrastructure only through typed tools and verified fixes (<a href="https://github.com/sramireddy2/NetTwin">NetTwin</a>).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🌐 Distributed Systems</h3>
      Partitioned streams, ordering and windowed processing with Kafka and Spark (<a href="https://github.com/sramireddy2/marta-headway">Headway</a>), and workers that autoscale on queue depth (<a href="https://github.com/sramireddy2/cellengine">cellengine</a>).
    </td>
    <td width="50%" valign="top">
      <h3>🧱 Backend Engineering</h3>
      REST and WebSocket APIs, Postgres, Redis, job queues and typed tool servers, shipped with Docker, CI and real test suites.
    </td>
  </tr>
</table>

## 🚀 My Work

<img src="https://img.shields.io/badge/ML_Infrastructure_%26_AI_Systems-161B22?style=for-the-badge&logo=kubernetes&labelColor=0D1117&logoColor=39D353" alt="ML Infrastructure and AI Systems"/>

| Project | What it does | Built with |
|:--|:--|:--|
| 🕸️ **[NetTwin](https://github.com/sramireddy2/NetTwin)** | A team of AI agents troubleshoots a containerized digital twin of a network (FRR routers running OSPF and BGP, VLANs, nftables). Agents act only through two typed MCP servers, and an independent verifier checks every fix before a person approves it. Benchmarked on 22 planted faults. | Python · MCP · containerlab · Docker |

<img src="https://img.shields.io/badge/Distributed_Systems_%26_Backend-161B22?style=for-the-badge&logo=apachekafka&labelColor=0D1117&logoColor=39D353" alt="Distributed Systems and Backend"/>

| Project | What it does | Built with |
|:--|:--|:--|
| 🚌 **[Headway](https://github.com/sramireddy2/marta-headway)** | Detects bus bunching in Atlanta in real time. Streams MARTA's GTFS-Realtime feed for ~175 buses into Kafka (partitioned by route to keep each line in order), measures gaps in Spark, and pushes a live map over WebSockets once a second. 202 tests plus JMH concurrency benchmarks. | Java 21 · Kafka · Spark · Spring Boot · Docker |
| 🧬 **[cellengine](https://github.com/sramireddy2/cellengine)** | Interactive single-cell RNA-seq clustering service. Django REST API, Postgres, a Redis job queue and S3 storage, with workers autoscaled on queue depth by KEDA on Kubernetes. Caching the expensive graph makes re-clustering take **~1 s instead of ~6 s**. | Django · PostgreSQL · Redis · Kubernetes |

<img src="https://img.shields.io/badge/Performance_%26_Algorithms-161B22?style=for-the-badge&logo=rust&labelColor=0D1117&logoColor=39D353" alt="Performance and Algorithms"/>

| Project | What it does | Built with |
|:--|:--|:--|
| 🟩 **[Wordle Solver](https://github.com/sramireddy2/rustwordlesolver)** | Entropy-driven solver with an exact branch-and-bound endgame. Solves all 2,315 answers in six guesses or fewer, averaging **3.46**, and benchmarks every answer in 2–3 s. | Rust |
| 🎵 **[fifths](https://github.com/sramireddy2/fifths)** | Real-time instrument tuner. YIN pitch detection is fed by a lock-free single-producer ring buffer, so the audio thread never takes a lock. | C++20 · CMake · miniaudio |

<img src="https://img.shields.io/badge/Apps_%26_Hackathons-161B22?style=for-the-badge&logo=devpost&labelColor=0D1117&logoColor=39D353" alt="Apps and Hackathons"/>

| Project | What it does | Built with |
|:--|:--|:--|
| 👁️ **[RetinAI](https://devpost.com/software/retinai-bfdi2u)** | Chrome extension that adapts any webpage to an accessibility profile, with Gemini on the DOM, ElevenLabs spoken summaries and Snowflake analytics. | Node.js · Firebase · Gemini |
| 🏎️ **[ApexLens](https://devpost.com/software/apexlens)** | AI race strategist for Formula 1. Embeds F1 telemetry into a Pinecone vector database so similarity search can surface comparable race situations, and Gemini turns them into live strategy insights like undercut calls and tire degradation. | Python · FastAPI · Pinecone · React |
| 🏥 **[LifeLine](https://devpost.com/software/lifeline-q1r42u)** | Computer-vision monitor for ICU patients: face, emotion and head-pose tracking with movement alerts and a live dashboard, to help nurses respond faster. | Python · MediaPipe · DeepFace |

## 🌱 Open Source

| Project | Merged PRs | Highlights |
|:--|:-:|:--|
| 🔥 **[TorchRL](https://github.com/pytorch/rl)**<br/><sub>PyTorch's RL library</sub> | [![Merged PRs in TorchRL](https://img.shields.io/github/issues-search/pytorch/rl?query=is%3Apr%20is%3Amerged%20author%3Asramireddy2&label=merged&style=flat-square&labelColor=0D1117&color=161B22&logo=github&logoColor=39D353)](https://github.com/pytorch/rl/pulls?q=is%3Apr+is%3Amerged+author%3Asramireddy2) | Found and fixed prioritized replay never updating its priorities in CQL training ([#4716](https://github.com/pytorch/rl/pull/4716))<br/>Found and fixed target networks updating once per batch instead of after every optimizer step when added with `register()` ([#4724](https://github.com/pytorch/rl/pull/4724)) |
| ☸️ **[KubeRay](https://github.com/kuberay-project/kuberay)**<br/><sub>Kubernetes operator for Ray</sub> | [![Merged PRs in KubeRay](https://img.shields.io/github/issues-search/kuberay-project/kuberay?query=is%3Apr%20is%3Amerged%20author%3Asramireddy2&label=merged&style=flat-square&labelColor=0D1117&color=161B22&logo=github&logoColor=39D353)](https://github.com/kuberay-project/kuberay/pulls?q=is%3Apr+is%3Amerged+author%3Asramireddy2) | Fixed the Redis cleanup Job for fault-tolerant clusters ([#5448](https://github.com/kuberay-project/kuberay/pull/5448)) |
| 🏭 **[Sample Factory](https://github.com/alex-petrenko/sample-factory)**<br/><sub>High-throughput RL framework</sub> | [![Merged PRs in Sample Factory](https://img.shields.io/github/issues-search/alex-petrenko/sample-factory?query=is%3Apr%20is%3Amerged%20author%3Asramireddy2&label=merged&style=flat-square&labelColor=0D1117&color=161B22&logo=github&logoColor=39D353)](https://github.com/alex-petrenko/sample-factory/pulls?q=is%3Apr+is%3Amerged+author%3Asramireddy2) | Made checkpoints saved before the 2022 model refactors load again ([#338](https://github.com/alex-petrenko/sample-factory/pull/338)) |

## 🛠️ Tech Stack

<p align="center"><b>Languages</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=python,java,cpp,c,rust,go,ts,js&theme=dark" alt="Python, Java, C++, C, Rust, Go, TypeScript, JavaScript"/>
</p>

<p align="center"><b>ML & Data</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=pytorch,sklearn&theme=dark" alt="PyTorch, scikit-learn"/>
  <br/>
  <img src="https://img.shields.io/badge/Ray-161B22?style=for-the-badge&logo=ray&labelColor=0D1117&logoColor=39D353" alt="Ray"/>
  <img src="https://img.shields.io/badge/Apache_Spark-161B22?style=for-the-badge&logo=apachespark&labelColor=0D1117&logoColor=39D353" alt="Apache Spark"/>
</p>

<p align="center"><b>Infrastructure & Backend</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,kafka,linux,githubactions&theme=dark" alt="Docker, Kubernetes, AWS, Kafka, Linux, GitHub Actions"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=spring,django,nodejs,postgres,redis&theme=dark" alt="Spring, Django, Node.js, PostgreSQL, Redis"/>
</p>

<p align="center"><b>Frontend</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=react,vue,tailwind&theme=dark" alt="React, Vue, Tailwind"/>
</p>

## 🐍 Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sramireddy2/sramireddy2/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sramireddy2/sramireddy2/output/github-snake.svg"/>
    <img alt="A snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/sramireddy2/sramireddy2/output/github-snake.svg"/>
  </picture>
</p>

<p align="center">
  <b>Let's talk about RL, ML infra, distributed systems or backend roles.</b><br/>
  <a href="mailto:sramireddy7@gatech.edu"><code>sramireddy7@gatech.edu</code></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:161B22,100:0D1117&height=4&section=footer" alt="" width="100%"/>
</p>
