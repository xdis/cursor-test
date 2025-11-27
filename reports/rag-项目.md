# RAG 项目情报速览

## 🎯 推荐技术栈
- **开源基线**：[Arindam200/awesome-ai-apps](https://github.com/Arindam200/awesome-ai-apps) 与 [Andrew-Jang/RAGHub](https://github.com/Andrew-Jang/RAGHub) 将 LangChain、LlamaIndex、自适应 RAG 等方案拉通，适合作为内部技术雷达。
- **GPU 端推理**：[NVIDIA/ChatRTX](https://github.com/NVIDIA/ChatRTX) 提供 TensorRT-LLM + Windows 本地部署范式，方便在 RTX 工作站上复用离线 RAG 聊天体验。
- **长时记忆与 GraphRAG**：[microsoft/kernel-memory](https://github.com/microsoft/kernel-memory) 补齐记忆层，[DEEP-PolyU/Awesome-GraphRAG](https://github.com/DEEP-PolyU/Awesome-GraphRAG) 则聚焦图谱增强，二者组合可覆盖“记忆 + 关系”型 RAG。
- **训练与评估学习包**：B 站课程（如 [BV1moUJBdEwu](https://www.bilibili.com/video/BV1moUJBdEwu)、[BV1cFugziEAy](https://www.bilibili.com/video/BV1cFugziEAy)）配合闲鱼超低价课程包，可让团队快速掌握 RAGAs、LightRAG、LangGraph 等关键技巧。

## 🗺️ 学习路径
1. **入门（0-1 周）**：按 BV1rgLczbEeU → BV1moUJBdEwu 的顺序完成概念、流程与评估指标对齐。
2. **进阶（2-3 周）**：跟随 BV1cFugziEAy 手写 Pipeline，或购买闲鱼 `RAG/Agent 行业落地课程包` 补齐 GraphRAG、LightRAG、Autogen 等实战案例。
3. **专项强化（4 周起）**：对照 GitHub 项目实现内嵌记忆（kernel-memory）或 GraphRAG；并按照小红书招聘 JD 制定多 Agent、向量检索、内容治理等专题训练营。

## 📚 资源分级
- **基础层**：B 站的 BV1hccSeJEUD / BV1Dp9qYcEzp 适合新人系统理解 RAG 三板斧（切分、检索、生成）。
- **进阶层**：GitHub 的 ChartRTX、kernel-memory、Awesome-GraphRAG 可直接拉出 PoC；闲鱼的 GraphRAG 本地部署/问答系统服务支持外包实验。
- **企业层**：小红书职位 (16092/15674/10786/16864 等) 揭示了真实业务的技能栈需求；搭配 `RAG 智能体开发服务` 可在短期内补齐专业交付能力。

## ⚠️ 风险提示
- **硬件/软件锁定**：ChatRTX 紧耦合 NVIDIA RTX + Windows，若未来需要迁移到 Linux/多云需提前评估。
- **数据治理缺口**：多数课程聚焦技术实现，仍需结合《数据治理制度规范合集》明确数据安全、主数据、分类分级等制度，否则 RAG 容易踩合规红线。
- **外包交付质量**：闲鱼服务商报价低且 SLA 不透明，应列出验收标准（Neo4j 可视化、评估报告、代码可维护性等）并签署保密协议。
- **人才竞争激烈**：小红书多岗位强调 Agentic RAG 与多模态处理，说明行业需求陡增，需尽早规划内部培养或联合招聘。

## 📦 JSON 片段
```1:23:results/rag-项目.json
{
  "analysis_summary": "GitHub 上的 RAG 技术栈正从单一检索增强扩展到 GraphRAG、TensorRT 等多模态与硬件优化方案；小红书招聘显示企业端正在大规模引入多 Agent + RAG 的研发生态；B站教学内容涵盖从基础 RAG、LangChain 到 Agentic RAG 的实战课程；闲鱼则出现大量围绕知识图谱、RAG 评估与代做服务的供给，方便 CTO 快速采购课程、工具或项目外包。",
  "top_items": [
    {
      "platform": "GitHub",
      "title": "Arindam200/awesome-ai-apps",
      "url": "https://github.com/Arindam200/awesome-ai-apps",
      "summary": "每天更新的开源 AI 应用清单，涵盖 RAG、Agent、工作流等 300+ 项目，便于快速对标行业实现。",
      "score": 9.5,
      "reason": "信息密度高且保持活跃，适合作为技术雷达。",
      "usage_scenario": "构建企业 RAG/Agent 路线图时，先用该列表筛选基线方案。",
      "tags": ["GitHub", "RAG", "agents", "trend"]
    },
    {
      "platform": "GitHub",
      "title": "NVIDIA/ChatRTX",
      "url": "https://github.com/NVIDIA/ChatRTX",
      "summary": "基于 TensorRT-LLM 的 Windows 本地 RAG 参考实现，提供检索管线、GPU 优化与 UI。",
      "score": 9.1,
      "reason": "官方示例展示了 GPU 上部署 RAG 的最佳实践。",
      "usage_scenario": "需要在 RTX 工作站上落地离线问答助手时直接复用。",
      "tags": ["TensorRT", "GPU", "Windows", "参考实现"]
    }
  ...
```
