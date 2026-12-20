<img src="assets/atlas.svg" width="100%" alt="Adnane Rahaoui · AI Engineering Student · Fès, Morocco">

### Hey, I’m Adnane.

I’m an AI engineering student at **Université Euro-Méditerranéenne de Fès** in Morocco. I work on language models and computer vision.

“Salam, bghit nkhelles la facture dyali” is how someone might ask to pay a bill in Morocco. A single sentence mixes Darija and French, all typed in Latin characters. That’s the kind of everyday language I want my models to understand.

[Connect on LinkedIn ↗](https://www.linkedin.com/in/adnane-rahaoui-138666163/) &nbsp; · &nbsp; [Projects](#selected-projects) &nbsp; · &nbsp; [Training logs](#training-logs) &nbsp; · &nbsp; [Background](#background)

## Selected projects

Each project links to a short technical write-up with results from my own tests.

<table>
<tr>
<td width="104" align="center"><img src="assets/voice.svg" width="76" alt="Voice"></td>
<td><strong><a href="https://github.com/Adnanex1/Adnanex1/tree/main/DarijaVoiceAgent">DarijaVoiceAgent ↗</a></strong> &nbsp; · &nbsp; Conversational AI<br>
I fine-tuned Qwen3 4B for Moroccan customer support. I connected it to speech recognition and a directory search, then built a way for callers to interrupt the agent mid-reply.<br>
<sub>QWEN3 &nbsp; / &nbsp; QLORA &nbsp; / &nbsp; FASTER-WHISPER &nbsp; / &nbsp; WEBSOCKETS</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/aya.svg" width="76" alt="Translation"></td>
<td><strong><a href="https://github.com/Adnanex1/Adnanex1/tree/main/Aya%20Expanse">Aya Expanse ↗</a></strong> &nbsp; · &nbsp; Multilingual translation<br>
I adapted Aya Expanse 8B with 4-bit QLoRA. Readers can choose among 11 languages, adjust the tone and ask why a sentence was translated a certain way.<br>
<sub>PYTORCH &nbsp; / &nbsp; TRANSFORMERS &nbsp; / &nbsp; PEFT &nbsp; / &nbsp; FASTAPI</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/sign.svg" width="76" alt="Gesture tracking"></td>
<td><strong><a href="https://github.com/Adnanex1/Adnanex1/tree/main/DarSign">DarSign ↗</a></strong> &nbsp; · &nbsp; Accessible home automation<br>
I used MediaPipe and a two-layer LSTM to recognize 12 gestures. I replayed the guide videos to investigate where hand tracking and gesture recognition disagree.<br>
<sub>MEDIAPIPE &nbsp; / &nbsp; TENSORFLOW &nbsp; / &nbsp; OPENCV &nbsp; / &nbsp; FLASK</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/defense.svg" width="76" alt="Network defense"></td>
<td><strong><a href="https://github.com/Adnanex1/Adnanex1/tree/main/Defendra">Defendra ↗</a></strong> &nbsp; · &nbsp; Network defense<br>
I built a dashboard that shows which traffic features contributed to each alert. I also tested two forecasting pipelines and made sure a damaged model file can’t disable both.<br>
<sub>SCIKIT-LEARN &nbsp; / &nbsp; KERAS &nbsp; / &nbsp; FASTAPI &nbsp; / &nbsp; REACT</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/vision.svg" width="76" alt="Medical imaging"></td>
<td><strong><a href="https://github.com/Adnanex1/Adnanex1/tree/main/MediVision360">MediVision360 ↗</a></strong> &nbsp; · &nbsp; Medical imaging research<br>
I worked on image review with ResNet50 and MobileNetV2. I changed the API to return an error if the brain scan model is unavailable, so a preset result can’t be mistaken for a prediction. Research use only.<br>
<sub>RESNET50 &nbsp; / &nbsp; MOBILENETV2 &nbsp; / &nbsp; OPENCV &nbsp; / &nbsp; REACT</sub></td>
</tr>
</table>

## Sample results

<details>
<summary><strong>How did the agent respond to the bill request?</strong></summary>

> فهمت طلبك. عطيني رقم الهاتف المرتبط بالفاتورة.

The model asked for the phone number associated with the bill. This was a local text exchange. No transaction took place.

[See the conversation and test results →](https://github.com/Adnanex1/Adnanex1/tree/main/DarijaVoiceAgent)
</details>

<details>
<summary><strong>What did Aya produce offline?</strong></summary>

| English input | French output |
| --- | --- |
| The train arrives at the station tomorrow morning. | Le train arrive à la gare demain matin. |

[See the fine-tuning run →](https://github.com/Adnanex1/Adnanex1/tree/main/Aya%20Expanse)
</details>

## Training logs

<img src="assets/training.svg" width="100%" alt="Logged training loss for Aya Expanse 8B dropped from 1.914 to 0.807 between steps 50 and 1,500. Qwen3 4B went from 2.978 to 0.313 between steps 10 and 120.">

I tracked training loss on two different datasets. Each chart has its own scale. I use sample conversations and translations to check what the models actually produce.

## Tools I work with

<img src="assets/tools.svg" width="100%" alt="Scrolling collection of my AI, software and infrastructure tools. The complete list follows.">

<details>
<summary>Explore all 72 tools and technologies</summary>

**Machine learning and data**

Python · PyTorch · TensorFlow · Hugging Face · OpenCV · scikit-learn · Keras · NumPy · pandas · MediaPipe · YOLO · Jupyter · MATLAB · Matplotlib · Seaborn · CUDA · Transformers · PEFT · bitsandbytes · TRL · Whisper · Ollama · llama.cpp · vLLM

**Web applications and APIs**

React · TypeScript · Next.js · FastAPI · Vue.js · Three.js · JavaScript · HTML5 · CSS · Tailwind CSS · Vite · Node.js · Flask · Gradio · Socket.IO · WebSockets · Axios · Pydantic · Uvicorn · Leaflet · Recharts · Framer Motion · Zustand · TanStack Query

**Infrastructure, testing and integrations**

Docker · PostgreSQL · Redis · Git · GitHub · Qdrant · Grafana · Prometheus · Sentry · Langfuse · SQLAlchemy · pytest · GitHub Actions · PowerShell · Bash · npm · Azure Speech · Coqui TTS · Twilio · WhatsApp API · Tesseract · PaddleOCR · EasyOCR · Scapy

<sub>Brand icons from <a href="https://simpleicons.org/">Simple Icons</a>. The tool list includes integrations and development environments.</sub>

</details>

## Background

- **Université Euro-Méditerranéenne de Fès** · AI engineering degree in progress, expected 2029.
- **Abajad IA** · During my 2026 internship, I worked on fine-tuned agents and web integration for business workflows.
- **École Supérieure de Technologie de Nador** · DUT in Artificial Intelligence and Data Engineering, 2026.
- **Groupe Sonasid** · AI internship, 2024. I also provided technical support for NASA Space Apps in Oujda that year.

---

**[Connect on LinkedIn ↗](https://www.linkedin.com/in/adnane-rahaoui-138666163/)** · I’m happy to walk through a project and explain the engineering choices behind it.

<sub>© 2026 Adnane Rahaoui · <a href="https://github.com/Adnanex1/Adnanex1/blob/main/LICENSE">Portfolio rights</a></sub>
