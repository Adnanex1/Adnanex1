[← Adnane Rahaoui](https://github.com/Adnanex1) &nbsp; / &nbsp; Conversational AI

# DarijaVoiceAgent

I wanted a caller to be able to ask about a bill in Moroccan Darija, even when they write Arabic words in Latin characters. I fine-tuned Qwen3 4B with QLoRA and connected the dialogue system to a registry of customer service tools.

<img src="results.svg" width="100%" alt="Qwen3 4B trained for 123 steps. Training loss went from 2.978 at step 10 to 0.313 at step 120.">

## A turn from a local conversation

| Speaker | Message |
| --- | --- |
| Caller | Salam, bghit nkhelles la facture dyali |
| Agent | فهمت طلبك. عطيني رقم الهاتف المرتبط بالفاتورة. |

The caller asks to pay a bill. The agent asks which phone number the bill belongs to. This was a text exchange with the fine-tuned model. No payment or phone call took place.

## How I built it

The voice path streams audio over WebSockets. Faster-Whisper transcribes the caller, the agent selects a reply or tool, and speech synthesis reads the response. When the caller interrupts, the voice gateway can stop playback and listen again.

| Local check | Result |
| --- | --- |
| Qwen3 4B adapter | Rank 16, 33,030,144 stored adapter parameters |
| Validation loss | 0.446 at step 50 and 0.343 at step 100 |
| Tool registry and input filters | 30 tests passed, including a check that provider errors do not reveal caller details |
| Next.js dashboard | 9 static pages generated |

The checks cover model inference, application logic and the dashboard build. A live call through a carrier needs separate verification.

**Model record** · Adapter SHA-256 prefix `4ac5f0e5e1eb4a92` · Local run on 20 December 2026.

---

**Other projects** &nbsp; [Aya Expanse](https://github.com/Adnanex1/Adnanex1/tree/main/Aya%20Expanse) &nbsp; · &nbsp; [DarSign](https://github.com/Adnanex1/Adnanex1/tree/main/DarSign) &nbsp; · &nbsp; [Defendra](https://github.com/Adnanex1/Adnanex1/tree/main/Defendra) &nbsp; · &nbsp; [MediVision360](https://github.com/Adnanex1/Adnanex1/tree/main/MediVision360)
