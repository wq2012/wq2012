# Hi, I'm Quan Wang (王泉) 👋

**Senior Staff Software Engineer & Tech Lead Manager @ Google DeepMind** · **IEEE Senior Member** · **Textbook Author**

I currently work on **Gemini Audio** in the **GenAI** department at Google DeepMind (NYC). Previously, I led the **Hotword Modeling** and **Speaker, Voice & Language** teams at Google DeepMind, shipping server-side and on-device speech models powering Google Search, YouTube, Google Cloud, Pixel Recorder, and Android.

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=cB62SPcAAAAJ)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-100%2B_Models-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/wq2012)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--5483--0243-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0000-0001-5483-0243)
[![Website](https://img.shields.io/badge/Website-wangquan.me-2563EB?style=flat)](https://wangquan.me/)
[![Full CV](https://img.shields.io/badge/Full_CV-Publications_%26_Media-111827?style=flat)](https://wq2012.github.io/CurriculumVitae/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/wangquan/)

---

## 🎙️ Open-Source Projects, Papers & Pretrained Models

### Speaker Verification & Speaker Diarization

| Project | Highlights | Paper | Models / Demo |
| :--- | :--- | :--- | :--- |
| [**FlaxSpeaker**](https://github.com/wq2012/FlaxSpeaker) | JAX/Flax speaker verification & end-to-end spectral diarization (`SimAM-ERes2Conformer`, 7 backbones, 10 losses, zero-JAX ONNX/TFLite, `pip install flaxspeaker`) | [arXiv:2612.45261](https://arxiv.org/abs/2612.45261) | [61 HF Models](https://huggingface.co/collections/wq2012/flaxspeaker) · [PyPI](https://pypi.org/project/flaxspeaker/) |
| [**FlaxSegment**](https://github.com/wq2012/FlaxSegment) | Clean-room Apache-2.0 JAX/Flax neural speaker segmentation, VAD, OSD & SCD (6 architectures, zero-JAX ONNX & PyTorch, `pip install flaxsegment`) | — | [8 HF Models](https://huggingface.co/collections/wq2012/flaxsegment) · [PyPI](https://pypi.org/project/flaxsegment/) |
| [**diarizers**](https://github.com/diarizers-community/diarizers) | Unified Apache-2.0 multilingual ASR + forced alignment + overlap-aware diarization + DiarizationLM-Gemma-4 (`pip install diarizers`) | [arXiv:2401.03506](https://arxiv.org/abs/2401.03506) | [HF Models](https://huggingface.co/diarizers-community) · [PyPI](https://pypi.org/project/diarizers/) · [Audio Space](https://huggingface.co/spaces/diarizers-community/diarizers) · [Text Space](https://huggingface.co/spaces/diarizers-community/DiarizationLM-GGUF) |
| [**awesome-diarization**](https://github.com/wq2012/awesome-diarization) | Curated community list of speaker diarization frameworks, datasets, benchmarks, and papers | — | [Web Index](https://wq2012.github.io/awesome-diarization/) |
| [**SpectralCluster**](https://github.com/wq2012/SpectralCluster) | Refined, constrained, and multi-stage streaming spectral clustering (`pip install spectralcluster`) | [ICASSP '18](https://arxiv.org/abs/1710.10468) · [ICASSP '22](https://arxiv.org/abs/2109.11641) · [arXiv:2210.13690](https://arxiv.org/abs/2210.13690) | [PyPI](https://pypi.org/project/spectralcluster/) · [Docs](https://wq2012.github.io/SpectralCluster) |
| [**SimpleDER**](https://github.com/wq2012/SimpleDER) & [**mdeval**](https://github.com/wq2012/mdeval) | Lightweight DER/JER/WDER & pure-Python NIST `md-eval.pl` scoring (`pip install simpleder` / `mdeval`) | [ICASSP '18](https://arxiv.org/abs/1710.10468) · [Interspeech '24](https://www.isca-archive.org/interspeech_2024/huang24d_interspeech.html) | [PyPI (`simpleder`)](https://pypi.org/project/simpleder/) · [PyPI (`mdeval`)](https://pypi.org/project/mdeval/) |
| [**LinksCluster**](https://github.com/wq2012/LinksCluster) & [**wav2x**](https://github.com/wq2012/wav2x) | High-dimensional online clustering (`Links`) & standalone Conformer d-vector/LID frontend | [ICASSP '18](https://arxiv.org/abs/1801.10123) · [Odyssey '22](https://arxiv.org/abs/2202.12163) | [Conformer Models](https://huggingface.co/tflite-hub/conformer-speaker-encoder) |
| [**SpeakerVerSim**](https://github.com/wq2012/SpeakerVerSim) | Simulation framework for version control & migration of speaker recognition systems | [JSS 2024](https://doi.org/10.1016/j.jss.2024.112122) | — |
| [**google/speaker-id**](https://github.com/google/speaker-id) & [**google/uis-rnn**](https://github.com/google/uis-rnn) | Official Google `DiarizationLM` utilities, publication pages, and UIS-RNN *(archived)* | [DiarizationLM](https://arxiv.org/abs/2401.03506) · [UIS-RNN](https://arxiv.org/abs/1810.04719) | — |

### Personalized Speech Frontends & Audio Coding

| Project | Highlights | Paper | Models / Demo |
| :--- | :--- | :--- | :--- |
| [**voicefilter-lite**](https://github.com/wq2012/voicefilter-lite) | Open-source streaming & offline target speaker extraction (V1 multi-user + V2 Joint AEC, zero-JAX ONNX/TFLite, `pip install vflite`) | [Interspeech '20](https://arxiv.org/abs/2009.04323) · [ASRU '21](https://arxiv.org/abs/2107.01201) · [Interspeech '22](https://arxiv.org/abs/2209.06410) | [13 HF Models](https://huggingface.co/wq2012/voicefilter-lite) · [PyPI](https://pypi.org/project/vflite/) · [Live Space](https://huggingface.co/spaces/wq2012/voicefilter-lite) |
| [**personal_vad**](https://github.com/wq2012/personal_vad) | Open-source reproduction of Personal VAD 1.0 & 2.0 (`pip install personal-vad`) · [awesome-personal-vad](https://github.com/wq2012/awesome-personal-vad) | [Odyssey '20](https://arxiv.org/abs/1908.04284) · [Interspeech '22](https://arxiv.org/abs/2204.03793) | [13 HF Models](https://huggingface.co/collections/wq2012/personal-vad-6ac3b08d8ab3015b4a5694bf) · [PyPI](https://pypi.org/project/personal-vad/) · [Live Space](https://huggingface.co/spaces/wq2012/personal_vad) |
| [**tec**](https://github.com/wq2012/tec) | Textual Echo Cancellation (multi-source attention for TTS echo suppression) | [SLT '21](https://arxiv.org/abs/2008.06006) | [6 HF Models](https://huggingface.co/collections/wq2012/textual-echo-cancellation-6ac3b0f5a991a6bdae7e4fe9) · [PyPI](https://pypi.org/project/textual-echo-cancellation/) · [Live Space](https://huggingface.co/spaces/wq2012/tec) |
| [**wavenet_coding**](https://github.com/wq2012/wavenet_coding) | WaveNet-based low-rate (2.4 kb/s) parametric & closed-loop waveform speech coding | [ICASSP '18](https://arxiv.org/abs/1712.01120) | [5 HF Models](https://huggingface.co/collections/wq2012/wavenet-coding-6acacca140d3356db8147fdf) · [Live Space](https://huggingface.co/spaces/wq2012/wavenet-coding-demo) |

### Web Typography & Medical Imaging

| Project | Highlights | Paper | Models |
| :--- | :--- | :--- | :--- |
| [**mlfont**](https://github.com/wq2012/mlfont) | ML-driven web font subsetting & range-compact `unicode-range` slicing (1.56x–6.09x cold-cache speedup on CJK/LGC) | [arXiv:2610.24937](https://arxiv.org/abs/2610.24937) | [5 HF Models](https://huggingface.co/collections/wq2012/mlfont-6acd14ab599d62b8fe1d0d11) · [PyPI](https://pypi.org/project/mlfont/) |
| [**ribline**](https://github.com/wq2012/ribline) | Hybrid Semantic Context Forests + 3D U-Net + bilateral Viterbi matching for 3D CT rib centerline tracing | [arXiv:2610.16047](https://arxiv.org/abs/2610.16047) | [4 HF Models](https://huggingface.co/collections/wq2012/ribline-6acc107540d3356db84a9303) · [PyPI](https://pypi.org/project/ribline/) |
| [**kneeseg**](https://github.com/wq2012/kneeseg) | Multi-stage Semantic Context Forest for 3D MRI knee bone & cartilage segmentation (SKI10 / OAI) | [MICCAI MCV '13](https://arxiv.org/abs/1307.2965) | [5 HF Models](https://huggingface.co/collections/wq2012/knee-mri-segmentation-6ac3b162db0ef7c3f7095c4d) · [PyPI](https://pypi.org/project/kneeseg/) |

---

## 📚 Book & Online Courses

* **Textbook (Chinese):** [**《声纹技术：从核心算法到工程实践》**](https://github.com/wq2012/VoiceIdentityBook) (*Voice Identity Techniques: From Core Algorithms to Engineering Practice*, PHEI 2020, Distinguished Author Award)
* **Udemy Courses (English):** [Speaker Recognition](https://www.udemy.com/course/speaker-recognition/?referralCode=1914766AF241CE15D19A) · [A Tutorial on Speaker Diarization](https://www.udemy.com/course/diarization/?referralCode=21D7CC0AEABB7FE3680F)
* **Chinese Courses & Starter Code:** [机器之心声纹识别课程](https://jmq.xet.tech/s/4j70ZU) · [SpeakerRecognitionFromScratch](https://github.com/wq2012/SpeakerRecognitionFromScratch) · [SpeakerRecognitionCourseChinese](https://github.com/wq2012/SpeakerRecognitionCourseChinese)
* **Full Publication List, Talks, Patents & Media:** See [**CurriculumVitae**](https://wq2012.github.io/CurriculumVitae/)

---

<sub>*Disclaimer: Personal open-source repositories under `wq2012/*` and `diarizers-community/*` are independent community implementations and are not officially supported Google products.*</sub>
