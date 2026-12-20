[← Adnane Rahaoui](https://github.com/Adnanex1) &nbsp; / &nbsp; Medical imaging research

# MediVision360

My version of MediVision360 brings two image classification workflows into one interface. Researchers can inspect an image, its overlay and the scores returned by the model.

<img src="results.svg" width="100%" alt="ResNet50 and MobileNetV2 each returned two finite scores for an artificial 224 × 224 RGB input.">

## Two image pipelines

| Workflow | Model | Stored weight values | Output per image |
| --- | --- | ---: | --- |
| Brain scan | ResNet50 | 24,112,770 | 2 scores |
| Skin image | MobileNetV2 | 2,422,210 | 2 scores |

I checked both models with artificial 224 × 224 RGB inputs. Both produced finite values. These checks establish that the weights load and the models run. They do not establish clinical accuracy.

## Handling an unavailable model

I changed the brain scan endpoint to return an explicit service error when the model cannot load. This prevents a preset finding from being displayed as an analysis.

| Test condition | Observed response |
| --- | --- |
| Model loaded, artificial input | HTTP 200 with a model result |
| Model unavailable | HTTP 503 with no finding |
| React interface | Vite production build completed |

**Model records** · SHA-256 prefixes `b9f7bc64461178cb` for ResNet50 and `f84822b01e2bca9e` for MobileNetV2 · Local run on 20 December 2026.

Research use only. No patient images are shared here.

---

**Other projects** &nbsp; [DarijaVoiceAgent](https://github.com/Adnanex1/Adnanex1/tree/main/DarijaVoiceAgent) &nbsp; · &nbsp; [Aya Expanse](https://github.com/Adnanex1/Adnanex1/tree/main/Aya%20Expanse) &nbsp; · &nbsp; [DarSign](https://github.com/Adnanex1/Adnanex1/tree/main/DarSign) &nbsp; · &nbsp; [Defendra](https://github.com/Adnanex1/Adnanex1/tree/main/Defendra)
