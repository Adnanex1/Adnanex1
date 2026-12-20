[← Adnane Rahaoui](https://github.com/Adnanex1) &nbsp; / &nbsp; Multilingual NLP

# Aya Expanse

Sometimes I want a translation that sounds natural. When I’m learning a language, I also want to know why a phrase changed. I built both options into the same interface and added text extraction for images and documents.

<img src="results.svg" width="100%" alt="Aya Expanse 8B training loss went from 1.914 at step 50 to 0.807 at step 1,500.">

## A translation from the local API

**English**<br>
The train arrives at the station tomorrow morning.

**French**<br>
Le train arrive à la gare demain matin.

The API returned this sentence offline with the translation adapter enabled. I used the default natural translation mode and deterministic decoding.

## What changed during training

I used 4-bit quantization and a rank-16 LoRA adapter. The adapter contains 41,943,040 parameters. I tracked validation loss separately from training loss.

| Validation step | 300 | 600 | 900 | 1,200 | 1,500 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Loss | 0.8625 | 0.8532 | 0.8438 | 0.8369 | 0.8359 |

## What I verified

The FastAPI application served the interface, listed 11 languages and translated the example above. I added two tests for cases that are easy to overlook. If the languages match, the app can return the text without loading an 8B model. If the output is in the wrong language, the app retries once and reports the prompt it actually used.

I still need to evaluate translation quality across language pairs and styles.

**Model record** · Adapter SHA-256 prefix `ded7ccee8a094f2a` · Local run on 20 December 2026.

---

**Other projects** &nbsp; [DarijaVoiceAgent](https://github.com/Adnanex1/Adnanex1/tree/main/DarijaVoiceAgent) &nbsp; · &nbsp; [DarSign](https://github.com/Adnanex1/Adnanex1/tree/main/DarSign) &nbsp; · &nbsp; [Defendra](https://github.com/Adnanex1/Adnanex1/tree/main/Defendra) &nbsp; · &nbsp; [MediVision360](https://github.com/Adnanex1/Adnanex1/tree/main/MediVision360)
