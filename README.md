<div align="center">

# Connor Labianco

### Statistics & Data Science @ UC Santa Barbara · Data Science · AI/ML

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1000&color=8B9D83&center=true&vCenter=true&width=600&lines=Statistics+%2B+Data+Science;Applied+AI+%26+Machine+Learning;Real+products+for+real+problems" alt="Statistics and Data Science, Applied AI and Machine Learning, Real products for real problems" />

---

I study Statistics and Data Science at the University of California, Santa Barbara. I train and test models, build the data pipelines behind them, and ship the results as tools people can open and use. In summer 2026 I did NSF-funded machine learning research at the University of Rochester.

**Open to full-time roles in Data Science, Data Analytics, and AI/ML starting 2027. Open to relocation.**

[![Website](https://img.shields.io/badge/clabianco.fyi-8B9D83?style=for-the-badge&logo=googlechrome&logoColor=white)](https://clabianco.fyi)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-8B9D83?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/connorlabianco)
[![Email](https://img.shields.io/badge/Email-8B9D83?style=for-the-badge&logo=gmail&logoColor=white)](mailto:connoralabianco@gmail.com)

</div>

---

## Results at a Glance

| Project | Result | Tested on |
| :--- | :--- | :--- |
| **Music research** | **87.5%** of the top groups it found were real motifs, up from 50% | All 38 pieces of a dataset labeled by music experts |
| **UniTree** | **18%** lower error forecasting which courses will run | 1.07 million held-out predictions, checked against what UCSB really offered |
| **Speechably** | Agreement with human ratings of emotional tone up from 0.49 to **0.82** | 1,000 held-out sentences rated by people |
| **SuperUploader** | **0 of 196** hidden markers left after cleaning | Test files I made in 11 formats, with every cleaning option on |

---

## Research

### [Self-Supervised Motif Discovery in Symbolic Music](https://doi.org/10.60593/ur.d.33085124)

NSF Research Experience for Undergraduates, University of Rochester, 2026. Published poster, second author of six.

We trained a graph neural network to recognize a musical idea when it comes back changed, without labeled training examples. My part included the retrieval tests, five rhythm transformations used in training, and fixing a data error that had erased 1,939 minor-key labels.

![Python](https://img.shields.io/badge/Python-8B9D83?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-8B9D83?style=flat-square&logo=pytorch&logoColor=white)
![Graph Neural Networks](https://img.shields.io/badge/Graph_Neural_Networks-8B9D83?style=flat-square)
![Contrastive Learning](https://img.shields.io/badge/Contrastive_Learning-8B9D83?style=flat-square)

---

## Featured Projects

### [UniTree](https://github.com/connorlabianco/unitree-v2): four-year degree plans for UCSB

[Live site](https://unitree.clabianco.fyi)

- **Data pipeline:** joins a 13,350-course catalog with about 106,000 grade records from three public sources in PostgreSQL
- **Forecasting:** a calibrated gradient-boosting model predicts which courses will run each quarter, tested only on later quarters
- **Planning:** builds a plan for all 113 full majors from prerequisites, unit limits and course timing, then runs each one through an automated rule checker

![Python](https://img.shields.io/badge/Python-8B9D83?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-8B9D83?style=flat-square&logo=postgresql&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-8B9D83?style=flat-square&logo=scikit-learn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-8B9D83?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-8B9D83?style=flat-square&logo=docker&logoColor=white)

### [Speechably](https://github.com/connorlabianco/speechably): a private speaking coach

[Live site](https://speechably.clabianco.fyi)

- **On your device:** transcription, voice tone and word tone models all run in the browser, and no audio is uploaded by default
- **Small models:** compressed a speech emotion model 91%, from 1,275 MB to 111 MB, losing at most 0.008 AUROC against human listener labels on 4,769 acted clips
- **Clear limits:** it does better on acted speech than on everyday video, and I tested both

![PyTorch](https://img.shields.io/badge/PyTorch-8B9D83?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-8B9D83?style=flat-square&logo=huggingface&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-8B9D83?style=flat-square&logo=onnx&logoColor=white)
![React](https://img.shields.io/badge/React-8B9D83?style=flat-square&logo=react&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-8B9D83?style=flat-square&logo=cloudflare&logoColor=white)

### [CampusPilot](https://github.com/connorlabianco/CampusPilot): Canvas courses, turned into a study coach

[Chrome Web Store](https://chromewebstore.google.com/detail/fimfldjklciihkiipnncdgkbegkkcdim) · [Website](https://campuspilot.clabianco.fyi/) · [What's new](https://campuspilot.clabianco.fyi/changelog.html)

- **Practice from your own lectures:** ten question types, flashcards, and a study plan that fits your deadlines and free time
- **Checked answers:** a second model checks new answer keys against the lecture, and code reworks the calculation questions
- **Tested for bias:** in 1,647 saved AI-written questions, the correct choice was the longest one 52% of the time, against 25% by chance, so I added a filter for answers that give themselves away
- **Private:** no CampusPilot server stores your coursework. Lecture text goes only to the AI service you choose

![JavaScript](https://img.shields.io/badge/JavaScript-8B9D83?style=flat-square&logo=javascript&logoColor=white)
![Chrome Extension](https://img.shields.io/badge/Chrome_Extension_%28MV3%29-8B9D83?style=flat-square&logo=googlechrome&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_%2F_Gemma-8B9D83?style=flat-square&logo=google&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-8B9D83?style=flat-square)

### [SuperUploader](https://github.com/connorlabianco/SuperUploader): private, painless file uploads

[Chrome Web Store](https://chromewebstore.google.com/detail/superuploader/elhlcnmpnicdnbcbeicjpbbnklcjdhjo) · [Website](https://superuploader.clabianco.fyi)

- **Removes hidden data:** strips location, device, author and editing history from photos, videos, audio, PDFs and Office files before they leave your computer
- **Makes files fit:** when a site states a size limit or only takes certain formats, it offers to shrink photos and videos, turn iPhone photos into JPG, or turn documents into PDF
- **Fixes the upload box:** drop several files or a whole folder on sites that take one file at a time, then review the list, spot duplicates or zip them before anything is sent
- **Runs on your device:** no servers. Compression uses MozJPEG in WebAssembly, which took a 12-megapixel test photo from 4 MB to 187 KB
- **Tested:** 44 automated checks, plus a recovery test that tries 8 ways to get removed data back

![JavaScript](https://img.shields.io/badge/JavaScript-8B9D83?style=flat-square&logo=javascript&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-8B9D83?style=flat-square&logo=webassembly&logoColor=white)
![Chrome Extension](https://img.shields.io/badge/Chrome_Extension_%28MV3%29-8B9D83?style=flat-square&logo=googlechrome&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-8B9D83?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-8B9D83?style=flat-square&logo=githubactions&logoColor=white)

### [FreeMove](https://github.com/connorlabianco/FreeMove): free up a full Windows drive

An open-source tool that moves big folders to another drive and leaves a link behind, so programs still find them. Created by Luca De Martini, now maintained by [fengyec2](https://github.com/fengyec2/FreeMove). I contributed a feature to the main project and took it further in my own version.

- **Merged into the main project:** [recommended moves](https://github.com/fengyec2/FreeMove/commit/fc22df34101fcb5d63722958a1a18f003d04c301), a 1,049-line feature that scans the Windows drive, ranks the largest movable folders and moves them in one batch
- **My version:** 6,900+ lines of C# added across 31 files and 4 releases, including move history with undo, a move queue, and warnings for risky folders
- **Crash recovery:** every move is written to a journal first, so the next launch finishes or rolls back one that was interrupted
- **Files in use:** finds the programs holding a folder open and offers to close them and try again

![C#](https://img.shields.io/badge/C%23-8B9D83?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8B9D83?style=flat-square&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows_Forms-8B9D83?style=flat-square)
![Win32 API](https://img.shields.io/badge/Win32_API-8B9D83?style=flat-square)

---

## Technical Skills

<div align="center">

### Languages
![Python](https://img.shields.io/badge/Python-8B9D83?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-8B9D83?style=flat-square&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-8B9D83?style=flat-square&logo=javascript&logoColor=white)
![C++](https://img.shields.io/badge/C++-8B9D83?style=flat-square&logo=c%2B%2B&logoColor=white)
![Java](https://img.shields.io/badge/Java-8B9D83?style=flat-square&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-8B9D83?style=flat-square&logo=dotnet&logoColor=white)

### Data Science & Machine Learning
![Pandas](https://img.shields.io/badge/Pandas-D3D3D3?style=flat-square&logo=pandas&logoColor=black)
![NumPy](https://img.shields.io/badge/NumPy-D3D3D3?style=flat-square&logo=numpy&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-D3D3D3?style=flat-square&logo=scikit-learn&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-D3D3D3?style=flat-square&logo=pytorch&logoColor=black)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-D3D3D3?style=flat-square&logo=huggingface&logoColor=black)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-D3D3D3?style=flat-square&logo=onnx&logoColor=black)
![Matplotlib](https://img.shields.io/badge/Matplotlib-D3D3D3?style=flat-square&logoColor=black)
![Seaborn](https://img.shields.io/badge/Seaborn-D3D3D3?style=flat-square&logoColor=black)

### Building
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-D3D3D3?style=flat-square&logo=postgresql&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-D3D3D3?style=flat-square&logo=fastapi&logoColor=black)
![Flask](https://img.shields.io/badge/Flask-D3D3D3?style=flat-square&logo=flask&logoColor=black)
![React](https://img.shields.io/badge/React-D3D3D3?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-D3D3D3?style=flat-square&logo=node.js&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-D3D3D3?style=flat-square&logo=docker&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-D3D3D3?style=flat-square&logo=githubactions&logoColor=black)
![Git](https://img.shields.io/badge/Git-D3D3D3?style=flat-square&logo=git&logoColor=black)
![Cloudflare](https://img.shields.io/badge/Cloudflare-D3D3D3?style=flat-square&logo=cloudflare&logoColor=black)

</div>

---

<div align="center">

</div>
