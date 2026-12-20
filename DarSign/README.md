[← Adnane Rahaoui](https://github.com/Adnanex1) &nbsp; / &nbsp; Gesture recognition

# DarSign

I built DarSign to translate a hand movement into a home command. The web interface connects a camera feed to a gesture classifier and a 3D view of the home.

<img src="results.svg" width="100%" alt="Across 12 guide clips, 4,166 frames yielded 1,256 usable overlapping input windows.">

## What the model sees

MediaPipe tracks up to two hands. Each frame contributes 126 values from 21 landmarks per hand in three dimensions. A two-layer LSTM reads 30 frames at a time and returns 12 gesture scores. The app checks repeated predictions before dispatching an action.

## Local video run

I ran all 12 guide clips through hand tracking and the saved classifier. A window qualified for inference if at least 27 of its 30 frames contained hand landmarks. The chart shows how much usable input each clip supplied. Consecutive windows overlap.

| Clip | Guide gesture | Frames | Usable windows |
| ---: | --- | ---: | ---: |
| 01 | Close door | 324 | 13 |
| 02 | Lights off | 374 | 162 |
| 03 | Lights on | 335 | 149 |
| 04 | Next track | 352 | 163 |
| 05 | Open door | 378 | 76 |
| 06 | Play music | 317 | 37 |
| 07 | Prev track | 366 | 177 |
| 08 | Stop music | 313 | 54 |
| 09 | System sleep | 359 | 142 |
| 10 | Volume down | 369 | 147 |
| 11 | Volume up | 347 | 116 |
| 12 | Wake word | 332 | 20 |

**What I learned.** The most frequent prediction often differed from the clip label. I use these counts to check how much motion reaches the classifier. Measuring command accuracy will require isolating the gesture within each clip and testing across different signers and camera angles.

## Application checks

The main page, 3D home and logo returned HTTP 200. The offline run used recorded inputs only. No Alexa routine or home device was triggered.

**Model record** · 156,748 stored weight values · SHA-256 prefix `77e6661660ff828b` · Local run on 20 December 2026.

---

**Other projects** &nbsp; [DarijaVoiceAgent](https://github.com/Adnanex1/Adnanex1/tree/main/DarijaVoiceAgent) &nbsp; · &nbsp; [Aya Expanse](https://github.com/Adnanex1/Adnanex1/tree/main/Aya%20Expanse) &nbsp; · &nbsp; [Defendra](https://github.com/Adnanex1/Adnanex1/tree/main/Defendra) &nbsp; · &nbsp; [MediVision360](https://github.com/Adnanex1/Adnanex1/tree/main/MediVision360)
