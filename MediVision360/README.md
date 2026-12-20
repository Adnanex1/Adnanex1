[← Adnane Rahaoui](https://github.com/Adnanex1) &nbsp; / &nbsp; Medical imaging research

# MediVision360

What should a medical imaging interface show when a model fails to load? I found a preset response in the brain scan workflow that could be mistaken for a prediction. I removed it and tested both the successful and unavailable states.

<img src="results.svg" width="100%" alt="ResNet50 and MobileNetV2 each returned two finite scores for an artificial 224 × 224 RGB input.">

## Two image pipelines

| Workflow | Model | Stored weight values | Output per image |
| --- | --- | ---: | --- |
| Brain scan | ResNet50 | 24,112,770 | 2 scores |
| Skin image | MobileNetV2 | 2,422,210 | 2 scores |

I checked both models with artificial 224 × 224 RGB inputs. Both produced finite values. These checks establish that the weights load and the models run. They do not establish clinical accuracy.

## Handling an unavailable model

I deliberately made the model unavailable for one test, then restored it and sent the same artificial image through the API again.

| Test condition | Observed response |
| --- | --- |
| Model loaded, artificial input | HTTP 200 with a model result |
| Model unavailable | HTTP 503 with no finding |
| React interface | Vite production build completed |

**Model records** · SHA-256 prefixes `b9f7bc64461178cb` for ResNet50 and `f84822b01e2bca9e` for MobileNetV2 · Local run on 20 December 2026.

Research use only. No patient images are shared here.

---

**Other projects** &nbsp; [DarijaVoiceAgent](https://github.com/Adnanex1/Adnanex1/tree/main/DarijaVoiceAgent) &nbsp; · &nbsp; [Aya Expanse](https://github.com/Adnanex1/Adnanex1/tree/main/Aya%20Expanse) &nbsp; · &nbsp; [DarSign](https://github.com/Adnanex1/Adnanex1/tree/main/DarSign) &nbsp; · &nbsp; [Defendra](https://github.com/Adnanex1/Adnanex1/tree/main/Defendra)
