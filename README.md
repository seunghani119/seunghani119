<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Hi,%20I'm%20S%20👋&fontColor=ffffff&fontSize=52&fontAlignY=38&desc=AI·빅데이터학과%20@%20Woosong%20University&descAlignY=60&descSize=18" width="100%"/>

<a href="https://github.com/seunghani119/stt_qwen_test">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=76B900&center=true&vCenter=true&width=640&lines=Offline+AI+on+a+single+RTX+3070;5+models+%C2%B7+7GB+VRAM+%C2%B7+No+cloud+API;Speech+%E2%86%92+Subtitles+%E2%86%92+Translation%2C+live" alt="typing"/>
</a>

### 클라우드 없이, 내 GPU 한 장으로 돌아가는 AI를 만듭니다.
### 감으로 고르지 않고, 직접 재서 고릅니다.

![GPU](https://img.shields.io/badge/GPU-RTX%203070%208GB-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Models](https://img.shields.io/badge/Models-5%20in%207GB%20VRAM-FF6F00?style=for-the-badge&logo=huggingface&logoColor=white)
![Cloud](https://img.shields.io/badge/Cloud%20API-0-1C3C3C?style=for-the-badge&logo=icloud&logoColor=white)

[![Gmail](https://img.shields.io/badge/Gmail-seunghani119%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:seunghani119@gmail.com)

</div>

---

## 🔥 지금 만드는 것

### [🎙️ stt_qwen_test](https://github.com/seunghani119/stt_qwen_test) — 인터넷 없이 도는 실시간 회의 자막

> 말하면 바로 자막. 누가 말했는지 나누고, 잡담은 버리고, 번역까지.
> **이 모든 걸 GPU 한 장(RTX 3070 8GB)에서.** 노트북은 Tailscale로 붙어서 자막만 받아 봅니다.

```
🎤 마이크 ─▶ Cohere STT ─▶ Nemotron + ERes2Net ─▶ Qwen3.5-4B ─▶ Hy-MT2
             (받아쓰기)     (화자 분리·인식)        (잡담 거르기)   (번역)
```

| 숫자로 보면 | |
|:---:|---|
| **5개 → 7GB** | 모델 5개를 VRAM 7GB 안에 넣으려고 양자화 버전을 직접 비교해서 골랐습니다 |
| **6종 × 414문장** | 번역 모델 6종을 회의 문장 414개와 시험 문제 36개로 붙여 보고 Hy-MT2-1.8B로 정했습니다 |
| **Windows ⇄ Mac** | 서버(Windows)와 클라이언트(Mac)를 나눠 WebSocket으로 주고받습니다 |

---

## 📂 프로젝트

| 프로젝트 | 한 줄 요약 | 기술 |
|---|---|---|
| [**☀️ TodayDo**](https://github.com/seunghani119/TodayDo_Team4) | 일정에 활동 장소의 기상청 예보를 붙이고 AI가 준비물을 알려 주는 일정 관리 프로그램 · **SW중심대학 경진대회 출품, 팀장** | C#, WPF |
| [**🤖 AI 포트폴리오 챗봇**](https://github.com/seunghani119/ai-portfolio-chatbot) | 내 포트폴리오 자료에서 찾아 면접 답변처럼 대신 답하는 RAG 챗봇 · **로컬 실행이라 비용 0원** | LangChain, Chroma, Ollama, Streamlit |
| [**📉 고객 이탈 예측**](https://github.com/seunghani119/11_12_churn_prediction) | 로지스틱 회귀·결정 트리·앙상블을 교차 검증과 그리드 서치로 비교 | scikit-learn, pandas |
| [**🎓 학생 관리 REST API**](https://github.com/seunghani119/BIT_StudentRestApi_1126) | ASP.NET Core로 만든 학생 정보 API 서버 | C#, ASP.NET Core |
| [**📘 혼공머신 정리노트**](https://github.com/seunghani119/HG_Code) | 『혼자 공부하는 머신러닝+딥러닝』 7~9장 (신경망, CNN, RNN)을 Keras 3로 다시 짠 기록 | Keras |

---

## 🛠 기술

**AI · 데이터**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![llama.cpp](https://img.shields.io/badge/llama.cpp-000000?style=flat-square&logo=meta&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**앱 · 서버**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-0C54C2?style=flat-square)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)

**도구**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" width="100%"/>
