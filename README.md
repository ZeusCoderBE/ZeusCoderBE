<p align="center">
  <img src="assets/hero-v4.svg" width="100%" alt="Hi, I'm Quang Huy (HuyQ) — AI Engineer. A 3D globe of the tools I work with rotates next to the intro." />
</p>

<p align="center">
  <a href="https://linkedin.com/in/huyhocdata"><img src="assets/contact-linkedin.svg" height="40" alt="LinkedIn" /></a>&nbsp;
  <a href="mailto:hdang1696@gmail.com"><img src="assets/contact-email.svg" height="40" alt="Email: hdang1696@gmail.com" /></a>&nbsp;
  <a href="https://huggingface.co/huyydangg"><img src="assets/contact-huggingface.svg" height="40" alt="Hugging Face" /></a>&nbsp;
  <a href="https://www.tiktok.com/@quanghuyai"><img src="assets/contact-tiktok.svg" height="40" alt="TikTok @quanghuyai" /></a>
</p>

## About me

AI Engineer with nearly 3 years of experience designing, developing, and optimizing production-grade LLM applications, RAG pipelines, and multi-agent systems across the finance, stock market, and legal domains. Experienced in LLM serving, retrieval optimization, AI infrastructure, and building scalable, cost-efficient AI solutions for enterprise environments.

- 🎓 **B.Eng. in Data Engineering** from Ho Chi Minh City University of Technology and Engineering.
- 🏆 **GPA: 3.61/4.0** | Graduated **Top 3** in the Data Engineering program (Cohort 21).
- 🚀 Focused on advancing AI engineering through building scalable LLM applications, multi-agent systems, and production-grade AI solutions.
- 🎬 Sharing my AI learning journey and technical insights on TikTok: [@quanghuyai](https://www.tiktok.com/@quanghuyai).

## Technical Stack

- **Languages:** Python, SQL, C++
- **AI/ML:** PyTorch, Transformers, Scikit-learn
- **LLM Engineering:** RAG, Multi-Agent Systems,
  LangChain, LangGraph, MCP
- **Databases:** PostgreSQL, Qdrant, Redis
- **Infrastructure:** FastAPI, Docker, vLLM,
  Kafka, CUDA

## Open source

<p align="center">
  <a href="https://huggingface.co/huyydangg/huydang-dek21-embedding">
    <img src="assets/embedding-v2.svg" width="100%" alt="huydang-dek21-embedding: a Vietnamese embedding model for legal documents. A 3D embedding space shows a query finding its nearest legal texts." />
  </a>
</p>

[**huydang-dek21-embedding**](https://huggingface.co/huyydangg/huydang-dek21-embedding) is a Vietnamese sentence-embedding model focused on legal documents, built for legal search and RAG. It was fine-tuned from `bkai-foundation-models/vietnamese-bi-encoder`, works with `sentence-transformers`, and peaked at **400K downloads per month**.

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("huyydangg/huydang-dek21-embedding")
vectors = model.encode(["Điều kiện ký hợp đồng lao động", "Thủ tục cấp giấy chứng nhận quyền sử dụng đất"])
```



<p align="center"><sub>Thanks for stopping by. Feel free to reach out about LLM apps, RAG or AI infrastructure.</sub></p>
