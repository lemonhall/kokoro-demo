# 安装基础库

	uv init kokoro-demo
	uv venv
	.venv\Scripts\activate

https://github.com/hexgrad/kokoro

	uv pip install kokoro>=0.7.11 soundfile

然后安装中文分词等底层：

	pip install misaki[zh]

![[Pasted image 20250220122955.png]]

模型大小其实也不算小了，327M


	中国中国人民不信邪也不怕邪，不惹事也不怕事，任何外国不要指望我们会拿自己的核心利益做交易，不要指望我们会吞下损害我国主权、安全、发展利益的苦果！
	
	ꭧʊ→ŋkwo↗ ꭧʊ→ŋkwo↗ ɻə↗nmi↗n pu↘ɕi↘nɕje↗ je↓ pu↘pʰa↘ ɕje↗, pu↘ ɻɤ↓ʂɨ↘ je↓ pu↘pʰa↘ ʂɨ↘, ɻə↘nxɤ↗ wai↘kwo↗ pu↗jau↘ ꭧɨ↓wa↘ŋ wo↓mən xwei↘ na↗ ʦɨ↘ʨi↓ tɤ xɤ↗ɕi→n li↘i↘ ʦwo↘ ʨjau→i↘, pu↗jau↘ ꭧɨ↓wa↘ŋ wo↓mən xwei↘ tʰwə→nɕja↘ swə↓nxai↘ wo↓kwo↗ ꭧu↓ʨʰɥɛ↗n, a→nʨʰɥɛ↗n, fa→ꭧa↓n li↘i↘ tɤ kʰu↓kwo↓!

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
