<p align="center">
  <img width="800" alt="LLM-0"
       src="https://github.com/user-attachments/assets/0cc855dc-c711-4e44-9e25-5c36df039306"
       style="max-width: 100%;" />

  <br/>
  <img src="https://readme-typing-svg.herokuapp.com?font=Noto+Sans+SC&weight=900&size=28&duration=3000&pause=800&color=000000&background=FFFFFF&center=true&vCenter=true&width=800&height=80&lines=🚀速通RAG、Agent、入门项目、面试八股｜上岸记录🎉"/>
  <br/>

  <a href="https://github.com/limouren2000/llms-dev-study/stargazers">
    <img src="https://img.shields.io/github/stars/limouren2000/llms-dev-study?style=for-the-badge&logo=github&color=brightgreen" />
  </a>
  <a href="https://github.com/limouren2000/llms-dev-study/network/members">
    <img src="https://img.shields.io/github/forks/limouren2000/llms-dev-study?style=for-the-badge&logo=github&color=blue" />
  </a>
  <a href="https://limouren2000.github.io/llms-dev-study/">
    <img src="https://img.shields.io/badge/在线文档-立即阅读-0078D7?style=for-the-badge&logo=readthedocs&logoColor=white" />
  </a>
  <!-- <a href="https://xhslink.com/m/AteKDs8OWml">
    <img src="https://img.shields.io/badge/xhs-小红书-ff2442?style=for-the-badge&logo=xiaohongshu" />
  </a> -->
</p>


本仓库为本人学习🔥大模型应用开发🔥时整理的核心学习资料，此学习路线主打 **“最快速上岸”**，全是干货无冗余扩展，💰以高效求职搞钱为第一要务💰。

欢迎阅读仓库内容，如果对你有用，**麻烦点一下 🌟 star，谢谢**！

📖 更适合阅读的网页版本：**[大模型应用开发在线文档](https://limouren2000.github.io/llms-dev-study/)**


# ✅ 导读

🚀 本项目为大模型应用开发 RAG 和 Agent 的**学习路线**和**面试八股**，包含最**基础的扫盲课程**，和**系统的优化课程**，主要是协助大家🧐快速入门🧐。

⚠️ 注意：因为 LangChain 官方的**包版本机制混乱**，这里的一些包大概率已经过时。**解决方案**也很简单：直接把报错和相关代码交给 Codex、Claude Code 或 Cursor，让它们根据当前依赖版本协助定位和修改。

📖 目录结构为五部分：

- [**0.LLM-Dev Study Router 文件夹**](https://github.com/limouren2000/llms-dev-study/tree/main/0.LLM-Dev%20Study%20Router)：大模型应用开发岗位学习路线总览，说明岗位边界、技术栈选择和整体学习顺序；
- [**1.RAG 文件夹**](https://github.com/limouren2000/llms-dev-study/tree/main/1.RAG)：RAG相关的项目Demo和课程；
- [**2.Agent 文件夹**](https://github.com/limouren2000/llms-dev-study/tree/main/2.Agent)：Agent相关的Demo和课程；
- [**3.Interview**](https://github.com/limouren2000/llms-dev-study/tree/main/3.Interview)：大模型RAG和Agent的面试八股；
- [**4.Paper-read 文件夹**](https://github.com/limouren2000/llms-dev-study/tree/main/4.Paper-read)：学习大模型免不了关注最新论文，但很多同学平时没有阅读论文的习惯。这里提供论文阅读相关的 Codex Skill，帮助你快速提炼论文精要、了解核心思想。

# ✅ LLM-Dev Study Router

本部分是整套学习路线的入口，用来说明大模型应用开发岗是什么、和普通后端开发/大模型算法岗有什么区别，以及不同基础的同学应该如何选择学习顺序。

- 🌹[路线介绍：大模型应用开发岗位学习路线](https://github.com/limouren2000/llms-dev-study/tree/main/0.LLM-Dev%20Study%20Router)
- 适合人群：想快速判断自己该先学后端开发、RAG/Agent，还是基于已有后端经验直接补 AI 应用落地技术栈的同学。
- 核心结论：大模型应用开发岗的技术栈可以概括为 **后端开发技术栈 + AI 落地相关技术栈**，本项目后续重点围绕 RAG、Agent、面试八股和论文阅读展开。


# ✅ RAG

本部分一共**四个部分**：

- llms-1和llms-2为B站上的🕶️**扫盲课**🕶️，两位Up主讲的清楚且简洁，主要是入门了解的，快速过一下即可；
- llms-3为Langchain官方出的RAG教程，视频部分这里展示了原版和国内翻译版，主要讲解了RAG过程中的主要流程及其优化点，**🔥建议重点看这个，面试会问很多优化点🔥**；
- llms-4为langchain是官方给出的**💡RAG项目💡**例子，这里会包含最基础的RAG项目的流程，保证你立马就能run起来，并且代码结构很简单。

## llms-1
### 视频地址（看整个系列）：
- https://www.bilibili.com/video/BV1qC4y1F7Dy
### 代码：
- 🌹代码地址（可运行版）：https://github.com/limouren2000/llms-dev-study/tree/main/1.RAG/llms-1/
  - note（✅建议下载运行这个✅）：本人运行代码，部分包的更新（原作者代码部分包过期）
  - original：原作者代码（同代码原址，不建议，可能需要更新包）
- 代码原址：https://github.com/blackinkkkxi/RAG_langchain/tree/main   
- 运行平台：除了langchain_hf，都可以在Colab运行；Kaggle都可以运行，Kaggle入门参考：[白嫖免费算力，量小但管够——Kaggle](https://mp.weixin.qq.com/s/SK5VXzx2zijzjc8OYJICKA)；
## llms-2
### 视频地址（看单篇既可）：
- https://www.bilibili.com/video/BV1Cp421R7Y7
### 代码：
- 🌹代码地址（可运行版）：https://github.com/limouren2000/llms-dev-study/tree/main/1.RAG/llms-2/
  - note（✅建议下载运行这个✅）：本人运行代码，部分包的更新（原作者代码部分包过期）
  - original：原作者代码（同代码原址，不建议，可能需要更新包）
- 代码原址：https://github.com/owenliang/rag-retrieval/tree/main  
- 运行平台：Kaggle运行，Kaggle入门参考：[白嫖免费算力，量小但管够——Kaggle](https://mp.weixin.qq.com/s/SK5VXzx2zijzjc8OYJICKA)；
## llms-3
### 视频地址（看整个系列）：
- 外网原视频（英文）：https://www.youtube.com/playlist?list=PLfaIDFEXuae2LXbO1_PKyVJiQ23ZztA0x
- 国内中文版：https://www.bilibili.com/video/BV1dm41127jc/
### 代码：
- 🌹代码地址（可运行版）：https://github.com/limouren2000/llms-dev-study/tree/main/1.RAG/llms-3/
  - note（✅建议下载运行这个✅）：本人运行代码，部分包的更新（原作者代码部分包过期）
  - original：原作者代码（同代码原址，不建议，可能需要更新包）
  - PPT：官方视频对应的PPT
- 代码原址：https://github.com/langchain-ai/rag-from-scratch/tree/main  
- 运行平台：Kaggle运行，Kaggle入门参考：[白嫖免费算力，量小但管够——Kaggle](https://mp.weixin.qq.com/s/SK5VXzx2zijzjc8OYJICKA)；
## llms-4（RAG入门项目）
### 代码：
- 🌹代码地址（✅本人更改过后的代码，可以直接运行✅）：https://github.com/limouren2000/chat-langchain-study/
- 代码原址（运行有问题，需要自己更改）：https://github.com/langchain-ai/chat-langchain
### 说明：
- langchain-chat是官方给出的RAG项目例子，也是我推荐给各位的入门级项目，应网友要求，录制了手把手运行视频，保证你能运行起来。
### 参考资料：
- https://www.bilibili.com/video/BV1eB4y1Z752/
- https://github.com/webup/agi-talks/blob/master/301-langchain-chatdoc/src/slides.md
- https://blog.langchain.dev/building-chat-langchain-2/

# ✅ Agent

本部分一共**四个部分**：

- **1.AI_Agent** 和 **2.QW_Agent** 是B站两个简单的 Agent Demo，比较通俗易懂，主要是入门了解的，快速过一下即可；
- **3.Google_and_Kaggle** 为谷歌联合Kaggle于2025.11.10——2025.11.14推出了他们的实践性课程 ——— AI Agent 强化课程。
- **4.Agent入门项目** 使用 MCP 快速搭建一个能够实际运行的 Agent，把前面学到的概念落实到完整项目中。



## 1.AI_Agent
### 视频地址：
- https://www.bilibili.com/video/BV1JV411F7Yj/
### 代码：
- 🌹代码地址（✅本人更改过后的代码，可以直接运行✅）：https://github.com/limouren2000/llms-dev-study/tree/main/2.Agent/1.AI_Agent
- 代码原址：https://github.com/parallel75/AI_Agent  
- 运行平台：本地

## 2.QW_Agent
### 视频地址：
- https://www.bilibili.com/video/BV1QF4m177Rx/
### 说明：
- 这个项目运行起来需要申请【千问相关key和api】，有坑，建议下载本人更改过后的代码，可以直接运行，千问更新版本需要代码更新，我已更改。
### 代码：
- 🌹代码地址（✅本人更改过后的代码，可以直接运行✅）：https://github.com/limouren2000/llms-dev-study/tree/main/2.Agent/2.QW_Agent
- 代码原址（运行有问题，需要自己更改）：https://github.com/owenliang/agent
- 运行平台：本地

## 3.Google_and_Kaggle

课程介绍官网：https://www.kaggle.com/learn-guide/5-day-agents  
下面是对整个课程的快速解读，可以让你更容易的上手Agent课程。

每天的课程都包含以下三部分：
1. 代码：课程视频中使用的配套代码。
2. 课程视频：官方课程的录播，整体节奏为：课程总览|课程大纲（白皮书）｜Q&A(类似圆桌会议)｜codelabs（课程配套代码解读）｜随堂小测｜总结。
3. 白皮书及其解读：相关技术的白皮书。

### 第1天——Agents介绍
1. 代码：https://github.com/limouren2000/llms-dev-study/tree/main/2.Agent/3.Google_and_Kaggle/1-Day/codelabs
2. 课程视频：https://www.bilibili.com/video/BV1UQm3BPEzX
3. 白皮书及其解读：
- 白皮书：https://github.com/limouren2000/llms-dev-study/blob/main/2.Agent/3.Google_and_Kaggle/1-Day/whitepaper/Introduction%20to%20Agents.pdf
- 播客：https://www.bilibili.com/video/BV12jmwBKEzx

### 第2天——Agent 工具以及与 （MCP） 的互作性
1. 代码：https://github.com/limouren2000/llms-dev-study/tree/main/2.Agent/3.Google_and_Kaggle/2-Day/codelabs
2. 课程视频：https://www.bilibili.com/video/BV1pHm3B9EN6/
3. 白皮书及其解读：
- 白皮书：https://github.com/limouren2000/llms-dev-study/blob/main/2.Agent/3.Google_and_Kaggle/2-Day/whitepaper/Agent%20Tools%20%26%20Interoperability%20with%20Model%20Context%20Protocol%20(MCP).pdf
- 播客：https://www.bilibili.com/video/BV127mwBvENJ/

### 第3天——上下文工程：会话和记忆
1. 代码：https://github.com/limouren2000/llms-dev-study/tree/main/2.Agent/3.Google_and_Kaggle/3-Day/codelabs
2. 课程视频：https://www.bilibili.com/video/BV1E8mRBMEMR/
3. 白皮书及其解读：
- 白皮书：https://github.com/limouren2000/llms-dev-study/blob/main/2.Agent/3.Google_and_Kaggle/3-Day/whitepaper/Context%20Engineering_%20Sessions%20%26%20Memory.pdf
- 播客：https://www.bilibili.com/video/BV1iqmwBQEBn/

### 第4天——Agent 质量
1. 代码：https://github.com/limouren2000/llms-dev-study/tree/main/2.Agent/3.Google_and_Kaggle/4-Day/codelabs
2. 课程视频：https://www.bilibili.com/video/BV1PBmYBpE8X/
3. 白皮书及其解读：
- 白皮书：https://github.com/limouren2000/llms-dev-study/blob/main/2.Agent/3.Google_and_Kaggle/4-Day/whitepaper/Agent%20Quality.pdf
- 播客：https://www.bilibili.com/video/BV1iqmwBQEtH/?

### 第5天——原型到生产

1. 代码：https://github.com/limouren2000/llms-dev-study/tree/main/2.Agent/3.Google_and_Kaggle/5-Day/codelabs
2. 课程视频：https://www.bilibili.com/video/BV1ArmYBnEJW/
3. 白皮书及其解读：
- 白皮书：https://github.com/limouren2000/llms-dev-study/blob/main/2.Agent/3.Google_and_Kaggle/5-Day/whitepaper/Prototype%20to%20Production.pdf
- 解读：https://www.bilibili.com/video/BV1qimwBpEqd/

## 4.Agent入门项目
- 这里是Agent的入门项目，使用 MCP 快速搭建一个 Agent：https://github.com/limouren2000/easy-mcp

# ✅ Interview
本部分包含两部分面试八股，是本人在找工作期间收集和整理的大模型应用开发八股文，本人实测，可以通过这些找到了一些大厂**高级AI研发工程师**相关岗位。
- [大模型应用开发八股](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=Mzk1NzgzMjY3OQ==&action=getalbum&album_id=3987723560113356813&scene=126&uin=&key=&devicetype=iMac+MacBookPro18%2C3+OSX+OSX+15.4.1+build(24E263)&version=13080a10&lang=zh_CN&nettype=WIFI&ascene=78&fontScale=100)
## RAG
- 详细介绍大模型（LLMs）RAG检索增强生成学习/面试过程中可能遇到的知识点，全文4w+字，按照处理流程整理：[大模型RAG知识笔记](https://mp.weixin.qq.com/s/zmUTGAMoljXSmnoo_cBQig)
## Agent
- 详细介绍大模型（LLMs）智能体Agent学习/面试过程中可能遇到的知识点，全文1w+字，按照模块整理：[大模型Agent知识笔记](https://mp.weixin.qq.com/s/TSioLS_RhrX57YEnY3mkag)

# ✅ Paper-read

本部分用于沉淀论文阅读相关的 Codex skills，方便把论文、arXiv、PDF、网页或截图整理成中文阅读笔记。

## paper-read-brief（论文速读精要）
- 🌹Skill 地址：https://github.com/limouren2000/llms-dev-study/tree/main/4.Paper-read/paper-read-brief
- 说明：将机器学习、深度学习、多模态、生成式 AI 等论文整理成中文速读精要，按原论文结构逐节提炼核心观点、方法机制、关键图表公式和实验结论。
- 适合场景：想快速读懂一篇论文的核心内容，但不需要完整长文精读。
- 示例：
  - [ReAct 速读精要](https://github.com/limouren2000/llms-dev-study/blob/main/4.Paper-read/paper-read-brief/examples/ReAct%E9%80%9F%E8%AF%BB%E7%B2%BE%E8%A6%81.md)
  - [Mem0 速读精要](https://github.com/limouren2000/llms-dev-study/blob/main/4.Paper-read/paper-read-brief/examples/Mem0%E9%80%9F%E8%AF%BB%E7%B2%BE%E8%A6%81.md)
  - [Graph of Thoughts 速读精要](https://github.com/limouren2000/llms-dev-study/blob/main/4.Paper-read/paper-read-brief/examples/Graph%20of%20Thoughts%20%E9%80%9F%E8%AF%BB%E7%B2%BE%E8%A6%81.md)
  - [Tree of Thoughts 速读精要](https://github.com/limouren2000/llms-dev-study/blob/main/4.Paper-read/paper-read-brief/examples/Tree%20of%20Thoughts%20%E9%80%9F%E8%AF%BB%E7%B2%BE%E8%A6%81.md)


## Star History

<a href="https://star-history.com/#limouren2000/llms-dev-study&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=limouren2000/llms-dev-study&type=Date&theme=dark&v=20261125" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=limouren2000/llms-dev-study&type=Date&v=20261125" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=limouren2000/llms-dev-study&type=Date&v=20261125" />
  </picture>
</a>
