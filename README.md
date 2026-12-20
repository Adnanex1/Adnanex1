<img src="assets/atlas.svg" width="100%" alt="Adnane Rahaoui · AI Engineering Student · Fès, Morocco">

### Salam, I’m Adnane.

I study artificial intelligence at **Université Euro-Méditerranéenne de Fès**. I’m especially interested in what happens when people switch languages mid-sentence, speak Moroccan Darija, or use their hands to communicate.

I fine-tune language models and build the interfaces around them. Two examples are a voice agent that handles interruptions and a gesture recognizer that turns a sequence of hand movements into a smart home command.

[Connect on LinkedIn ↗](https://www.linkedin.com/in/adnane-rahaoui-138666163/) &nbsp; · &nbsp; [Projects](#selected-projects) &nbsp; · &nbsp; [Training logs](#training-logs) &nbsp; · &nbsp; [Background](#background)

## Selected projects

<table>
<tr>
<td width="104" align="center"><img src="assets/voice.svg" width="76" alt="Voice"></td>
<td><strong>DarijaVoiceAgent</strong> &nbsp; · &nbsp; Conversational AI<br>
I fine-tuned Qwen3 4B on Moroccan Darija for customer support. The agent connects speech recognition, directory search and voice synthesis. Callers can interrupt a reply or ask for a human agent.<br>
<sub>QWEN3 &nbsp; / &nbsp; QLORA &nbsp; / &nbsp; FASTER-WHISPER &nbsp; / &nbsp; WEBSOCKETS</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/aya.svg" width="76" alt="Translation"></td>
<td><strong>Aya Expanse</strong> &nbsp; · &nbsp; Multilingual translation<br>
I adapted Aya Expanse 8B with 4-bit QLoRA. The translator offers 11 languages and lets readers choose a literal or natural translation, adjust formality and ask for a grammar explanation. It also takes text from documents and images.<br>
<sub>PYTORCH &nbsp; / &nbsp; TRANSFORMERS &nbsp; / &nbsp; PEFT &nbsp; / &nbsp; FASTAPI</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/sign.svg" width="76" alt="Gesture tracking"></td>
<td><strong>DarSign</strong> &nbsp; · &nbsp; Accessible home automation<br>
I use MediaPipe to track both hands and a two-layer LSTM to classify 30-frame sequences into 12 gesture classes. The app maps recognized gestures to audio feedback or Alexa routines and displays the home in 3D.<br>
<sub>MEDIAPIPE &nbsp; / &nbsp; TENSORFLOW &nbsp; / &nbsp; OPENCV &nbsp; / &nbsp; FLASK</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/defense.svg" width="76" alt="Network defense"></td>
<td><strong>Defendra</strong> &nbsp; · &nbsp; Network defense<br>
I built a dashboard that scores network flows, highlights the features behind each alert and shows how traffic changes over time. The detector combines a supervised classifier with rules. I also built training pipelines for LSTM and temporal CNN forecasts.<br>
<sub>SCIKIT-LEARN &nbsp; / &nbsp; KERAS &nbsp; / &nbsp; FASTAPI &nbsp; / &nbsp; REACT</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/vision.svg" width="76" alt="Medical imaging"></td>
<td><strong>MediVision360</strong> &nbsp; · &nbsp; Medical imaging research<br>
My version brings brain scan and skin image classification into one workspace. It pairs ResNet50 and MobileNetV2 with a web interface for reviewing image overlays and model scores. The results are for research use only.<br>
<sub>RESNET50 &nbsp; / &nbsp; MOBILENETV2 &nbsp; / &nbsp; OPENCV &nbsp; / &nbsp; REACT</sub></td>
</tr>
</table>

## Training logs

<img src="assets/training.svg" width="100%" alt="Logged training loss for Aya Expanse 8B dropped from 1.914 to 0.807 between steps 50 and 1,500. Qwen3 4B went from 2.978 to 0.313 between steps 10 and 120.">

These are the logged training losses from my two fine-tuning runs. Each chart has its own scale and dataset. The curves show how each run progressed. Translation quality and conversation quality need separate evaluation.

## Tools I work with

<img src="assets/tools.svg" width="100%" alt="Python, PyTorch, TensorFlow, Hugging Face, OpenCV, FastAPI, React and TypeScript">

I use **PEFT** and **bitsandbytes** for fine-tuning, **Next.js** for dashboards, and **PostgreSQL**, **Redis** and **Qdrant** for application data, session memory and retrieval.

## Background

- **Université Euro-Méditerranéenne de Fès** · AI engineering degree in progress, expected 2029.
- **Abajad IA** · During my 2026 internship, I worked on fine-tuned agents and web integration for business workflows.
- **École Supérieure de Technologie de Nador** · DUT in Artificial Intelligence and Data Engineering, 2026.
- **Groupe Sonasid** · AI internship, 2024. I also provided technical support for NASA Space Apps in Oujda that year.

---

**[Let’s connect on LinkedIn ↗](https://www.linkedin.com/in/adnane-rahaoui-138666163/)** &nbsp; · &nbsp; I’m happy to discuss the models, the trade-offs and what I learned.
