[← Adnane Rahaoui](https://github.com/Adnanex1) &nbsp; / &nbsp; Network defense

# Defendra

I built Defendra to help an analyst understand why a network flow triggered an alert. The dashboard shows traffic patterns, the model score and the features behind each decision.

<img src="results.svg" width="100%" alt="Seven API tests and 30 subtests passed. Both temporal model pipelines ran through training and inference.">

## From network flow to alert

The runtime scores flow statistics with a supervised classifier and a set of rules. An analyst can inspect the features behind the score, review earlier alerts and compare changes in traffic over time.

| Component | Local result |
| --- | --- |
| Detection | Loaded the saved scikit-learn SGD classifier and obtained a supervised score for a test flow |
| API | 7 tests and 30 subtests passed, covering health, detection, alerts, dashboard routes and response controls |
| Reliability | 2 regression tests passed. They check that alert sequences stay in chronological order and that the CNN still loads if the LSTM file is damaged. |
| Forecasting | Trained, saved and reloaded both an LSTM and a temporal CNN, then ran each through the forecast service |
| Dashboard | React production build completed with Vite |

## What the checks establish

I isolated packet capture and firewall operations during testing. The two forecasting models used 64 synthetic sequences to check the training and inference path. The operational detector uses the saved supervised classifier. Estimating forecast accuracy would require a separate set of labeled traffic observations.

**Model record** · Classifier SHA-256 prefix `318645903124afdb` · Local run on 20 December 2026.

---

**Other projects** &nbsp; [DarijaVoiceAgent](https://github.com/Adnanex1/Adnanex1/tree/main/DarijaVoiceAgent) &nbsp; · &nbsp; [Aya Expanse](https://github.com/Adnanex1/Adnanex1/tree/main/Aya%20Expanse) &nbsp; · &nbsp; [DarSign](https://github.com/Adnanex1/Adnanex1/tree/main/DarSign) &nbsp; · &nbsp; [MediVision360](https://github.com/Adnanex1/Adnanex1/tree/main/MediVision360)
