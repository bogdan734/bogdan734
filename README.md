<img src="assets/banner.svg" width="100%" alt="Bohdan Havryliuk, founder, CEO and chief engineer at Kalorad. Our own language models, trained from scratch on MareNostrum 5 with EuroHPC compute.">

<p>
<a href="https://kalorad.app"><img alt="kalorad.app" src="https://img.shields.io/badge/-kalorad.app-14112A?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNjAgMTYwIj48cGF0aCBkPSJNIDEwIDgwIEEgNzAgNzAgMCAwIDEgMTUwIDgwIiBmaWxsPSJub25lIiBzdHJva2U9IiNBNzhCRkEiIHN0cm9rZS13aWR0aD0iMTIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxwYXRoIGQ9Ik0gMTUwIDgwIEEgNzAgNzAgMCAwIDEgMTAgODAiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzIyRDNFRSIgc3Ryb2tlLXdpZHRoPSIxMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8%2BPHJlY3QgeD0iNTUiIHk9IjQ0IiB3aWR0aD0iMTgiIGhlaWdodD0iNzIiIHJ4PSI5IiBmaWxsPSIjRjVFRkU2Ii8%2BPHBhdGggZD0iTSA2NiA4MCBMIDExMCA0NCBNIDY2IDgwIEwgMTEwIDExNiIgc3Ryb2tlPSIjRjVFRkU2IiBzdHJva2Utd2lkdGg9IjE4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz48L3N2Zz4%3D&logoColor=E0B75A"></a>
<a href="https://www.linkedin.com/in/bohdan-havryliuk-370762386"><img alt="LinkedIn" src="https://img.shields.io/badge/-LinkedIn-14112A?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI0UwQjc1QSIgZD0iTTQuOTggMy41YTIuNSAyLjUgMCAxIDEgMCA1IDIuNSAyLjUgMCAwIDEgMC01ek0zIDloNHYxMkgzek05IDloMy44djEuN2guMDVjLjUzLTEgMS44NC0yLjA1IDMuNzgtMi4wNUMyMC42IDguNjUgMjEgMTEuMiAyMSAxNC41VjIxaC00di01LjhjMC0xLjQtLjAzLTMuMi0xLjk1LTMuMi0xLjk1IDAtMi4yNSAxLjUtMi4yNSAzLjFWMjFIOXoiLz48L3N2Zz4%3D&logoColor=E0B75A"></a>
<a href="mailto:bohdan@kalorad.app"><img alt="bohdan@kalorad.app" src="https://img.shields.io/badge/-bohdan%40kalorad.app-14112A?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI0UwQjc1QSIgZD0iTTMgNWgxOGExIDEgMCAwIDEgMSAxdjEyYTEgMSAwIDAgMS0xIDFIM2ExIDEgMCAwIDEtMS0xVjZhMSAxIDAgMCAxIDEtMXptMSAyLjNWMTdoMTZWNy4zbC04IDUuNC04LTUuNHpNNS42IDdsNi40IDQuM0wxOC40IDdINS42eiIvPjwvc3ZnPg%3D%3D&logoColor=E0B75A"></a>
</p>

I'm the founder, CEO and chief engineer of **[Kalorad](https://kalorad.app)**. We train our own language model from zero and build the assistant that runs on it inside a customer's own network. No calls to anyone else's AI, weights the customer can own outright, and a tokenizer made for Ukrainian.

It's for the people who can't send their documents to a foreign vendor: banks, hospitals, ministries, law firms.

Since November 2026 I also work as an AI engineer on contract at TechCom LLC (USA).

<img src="assets/stats-dark.svg" width="100%" alt="10,000 H100 GPU-hours on MareNostrum 5 from EuroHPC. 8.5B parameters, dense, trained from scratch on about 210B tokens, fine-tuning now. 5,000 A100 GPU-hours on Leonardo from EuroHPC, awarded in November 2026. First run: 683M parameters for $86.">

## How it's made

<img src="assets/pipeline-dark.svg" width="100%" alt="Corpus, tokenizer, pretraining on MareNostrum 5, fine-tuning, release, your network.">

**The model.** Our first full pretraining run finished in September: 683M parameters, 13.1B tokens, one GPU, $86 of compute. In October we trained two models on MareNostrum 5 at the Barcelona Supercomputing Center, on 10,000 H100 hours from the EuroHPC AI Factory call. The 1.3B mixture of experts, 60B tokens, runs the product today. The 8.5B dense model saw about 210B tokens: 150B in pretraining and 58B in continued training. On held-out Ukrainian text its base is level with Qwen3.5-9B-Base (0.607 against 0.609 bits per byte). In November EuroHPC awarded a second allocation, 5,000 A100 hours on Leonardo, and Kalorad joined NVIDIA Inception. I ported the training there with 96% scaling efficiency from 4 to 32 GPUs, ran two 20B-token data-mix experiments and merged them, which cut held-out loss by 2.3% in Ukrainian, 1.1% in English and 3.7% in Russian. I wrote the training stack (Slurm jobs, FSDP, torch.compile) and found the bug that had been making training 39% slower.

**The product.** Chat, projects that answer from the customer's own documents, and an agent that works with Google Workspace, Microsoft 365, KeyCRM, Bitrix24 and email. MCP in both directions. Add-ins for Word, Excel, PowerPoint and Outlook, an add-on for Google Workspace, desktop apps for Windows and macOS, and OpenAI-compatible Chat Completions and Responses APIs, so anything already built for those APIs plugs in unchanged.

**The team.** Two engineers have joined me. The code is closed. Results go to [LinkedIn](https://www.linkedin.com/in/bohdan-havryliuk-370762386) as they come, including the runs that go wrong.

## Open work

Most client work is under NDA. These are the public pieces.

<p>
<a href="https://github.com/bogdan734/agent-ide"><img src="assets/cards/agent-ide-dark.svg" width="49%" alt="agent-ide"></a>
<a href="https://github.com/bogdan734/crucible"><img src="assets/cards/crucible-dark.svg" width="49%" alt="crucible"></a>
</p>
<p>
<a href="https://github.com/bogdan734/speedrun-batch-scan"><img src="assets/cards/speedrun-batch-scan-dark.svg" width="49%" alt="speedrun-batch-scan"></a>
<a href="https://github.com/bogdan734/venue-cover"><img src="assets/cards/venue-cover-dark.svg" width="49%" alt="venue-cover"></a>
</p>
<p>
<a href="https://github.com/bogdan734/eva-ai-recruiter"><img src="assets/cards/eva-ai-recruiter-dark.svg" width="49%" alt="eva-ai-recruiter"></a>
<a href="https://github.com/bogdan734/cv-video-analytics"><img src="assets/cards/cv-video-analytics-dark.svg" width="49%" alt="cv-video-analytics"></a>
</p>

**Smaller experiments**, each with its numbers in the README: [retrieval-lab](https://github.com/bogdan734/retrieval-lab), [merge-lab](https://github.com/bogdan734/merge-lab), [mix-law-lab](https://github.com/bogdan734/mix-law-lab), [lr-schedules-lab](https://github.com/bogdan734/lr-schedules-lab), [kv-cache-lab](https://github.com/bogdan734/kv-cache-lab), [evalstats](https://github.com/bogdan734/evalstats), [bf16-lost-updates](https://github.com/bogdan734/bf16-lost-updates), [uk-tokenizer-bench](https://github.com/bogdan734/uk-tokenizer-bench), [agent-harness-eval](https://github.com/bogdan734/agent-harness-eval), [ledger](https://github.com/bogdan734/ledger).

**Also:** [conference-booking-api](https://github.com/bogdan734/conference-booking-api), [Nexus](https://github.com/bogdan734/Nexus), [dzencode-comments](https://github.com/bogdan734/dzencode-comments), [checkers-api](https://github.com/bogdan734/checkers-chinook-api), [brain-parsers](https://github.com/bogdan734/brain-parsers).

## Toolbox

<p>
<img alt="C#" src="https://img.shields.io/badge/-C%23-14112A?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI0UwQjc1QSIgZD0iTTEyIDEuNSAyMS4xIDYuNzV2MTAuNUwxMiAyMi41bC05LjEtNS4yNVY2Ljc1ek0xMiA2LjJhNS44IDUuOCAwIDEgMCA1LjAyIDguN2wtMi4yLTEuMjdBMy4yNyAzLjI3IDAgMSAxIDE0LjgyIDEwLjRsMi4yLTEuMjdBNS44IDUuOCAwIDAgMCAxMiA2LjJ6bTUuMyAzLjloLS44di44aC0uOHYtLjhoLS44di44aC0uNnYuOGguNnYuOGgtLjZ2LjhoLjZ2LjhoLjh2LS44aC44di44aC44di0uOGguNnYtLjhoLS42di0uOGguNnYtLjhoLS42em0tMS42IDEuNmguOHYuOGgtLjh6Ii8%2BPC9zdmc%2B&logoColor=E0B75A"> <img alt=".NET" src="https://img.shields.io/badge/-.NET-14112A?style=for-the-badge&logo=dotnet&logoColor=E0B75A"> <img alt="Python" src="https://img.shields.io/badge/-Python-14112A?style=for-the-badge&logo=python&logoColor=E0B75A"> <img alt="PyTorch" src="https://img.shields.io/badge/-PyTorch-14112A?style=for-the-badge&logo=pytorch&logoColor=E0B75A"> <img alt="CUDA" src="https://img.shields.io/badge/-CUDA-14112A?style=for-the-badge&logo=nvidia&logoColor=E0B75A"> <img alt="TypeScript" src="https://img.shields.io/badge/-TypeScript-14112A?style=for-the-badge&logo=typescript&logoColor=E0B75A"> <img alt="React" src="https://img.shields.io/badge/-React-14112A?style=for-the-badge&logo=react&logoColor=E0B75A"> <img alt="Tauri" src="https://img.shields.io/badge/-Tauri-14112A?style=for-the-badge&logo=tauri&logoColor=E0B75A"> <img alt="FastAPI" src="https://img.shields.io/badge/-FastAPI-14112A?style=for-the-badge&logo=fastapi&logoColor=E0B75A"> <img alt="Django" src="https://img.shields.io/badge/-Django-14112A?style=for-the-badge&logo=django&logoColor=E0B75A"> <img alt="PostgreSQL" src="https://img.shields.io/badge/-PostgreSQL-14112A?style=for-the-badge&logo=postgresql&logoColor=E0B75A"> <img alt="SQLite" src="https://img.shields.io/badge/-SQLite-14112A?style=for-the-badge&logo=sqlite&logoColor=E0B75A"> <img alt="Redis" src="https://img.shields.io/badge/-Redis-14112A?style=for-the-badge&logo=redis&logoColor=E0B75A"> <img alt="Docker" src="https://img.shields.io/badge/-Docker-14112A?style=for-the-badge&logo=docker&logoColor=E0B75A"> <img alt="Google Cloud" src="https://img.shields.io/badge/-Google%20Cloud-14112A?style=for-the-badge&logo=googlecloud&logoColor=E0B75A"> <img alt="Linux" src="https://img.shields.io/badge/-Linux-14112A?style=for-the-badge&logo=linux&logoColor=E0B75A"> <img alt="Swift" src="https://img.shields.io/badge/-Swift-14112A?style=for-the-badge&logo=swift&logoColor=E0B75A"> <img alt="Stripe" src="https://img.shields.io/badge/-Stripe-14112A?style=for-the-badge&logo=stripe&logoColor=E0B75A">
</p>

## Experience

- **AI Engineer (contract), TechCom LLC, USA**, since November 2026: computer vision and LLM tools for construction documents, an AI check-in agent.
- **AI Engineer (part-time contract), STL**, since August 2026: car make and model recognition, Ukrainian plate reading.
- **Backend & AI Developer, a payments company**, September to November 2026: the AI layer over its support messages.
- **Freelance full-stack and AI engineer**, 2020 to December 2026: C#/.NET, Python and TypeScript, including a team I led for one client from 2023 to 2025.
- **AI Trainer at Meta, then AI Training Contractor at Scale AI**, 2025 and 2026: reviewing and rating model output, mostly code.
- **BSc (Hons) Artificial Intelligence, De Montfort University**: final year, graduating in 2027, Level 5 average 73%.

<p align="center"><a href="mailto:bohdan@kalorad.app">bohdan@kalorad.app</a> · <a href="https://kalorad.app">kalorad.app</a> · <a href="https://www.linkedin.com/in/bohdan-havryliuk-370762386">LinkedIn</a></p>
