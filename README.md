# Srihith Rao

**Healthcare AI and backend engineer** · Computer Science undergraduate (2027) · Hyderabad, India

I build medical AI models and then try to break them. Every project below is tested on data from a
second hospital or source, reports 95% confidence intervals, and asks one question:
**is the model looking at the patient, or at the care around the patient?**

**Portfolio:** [rigel08.github.io/portfolio-site](https://rigel08.github.io/portfolio-site/) · **Paper:** [Sepsis or worried doctors? (PDF)](https://github.com/rigel08/sepsis-early-warning/blob/main/paper/worried_doctors.pdf)

## Healthcare AI

| Project | What I found | Stack |
| --- | --- | --- |
| [**Worried Doctors**](https://github.com/rigel08/sepsis-early-warning) · sepsis early warning | Predicts sepsis 6 h ahead on 40,336 ICU stays (AUROC 0.838 at the development hospital, 0.772 at an unseen one). A model that sees only *when* labs were ordered, with no values, matches a physiology-only model (0.783 vs 0.785), and that signal is what breaks at the new hospital. | Python · LightGBM · PyTorch · SHAP · Streamlit |
| [**Twelve to One**](https://github.com/rigel08/ecg-wearable-diagnosis) · ECG, hospital vs smartwatch | 12-lead PTB-XL model at macro AUROC 0.930, matching the published benchmark, and 0.852 at a hospital in another country. Lead I alone (a smartwatch) reaches 0.839: bundle-branch blocks survive, but inferior MI falls from 0.940 to 0.756. | PyTorch · 1D ResNet · Transformer · Grad-CAM · Gradio |
| [**Before the Labels**](https://github.com/rigel08/ecg-foundation-model) · ECG foundation model | Self-supervised (SimCLR) pretraining on 70,244 unlabelled ECGs (Germany, China). With only 1% of labels it lifts macro AUROC from 0.819 to 0.846 (CI excludes zero), and a frozen encoder beats a smartwatch-lead model trained from scratch on the same 171 ECGs (0.798 vs 0.767). The gain shrinks to +0.004 with all labels, and I report that too. | PyTorch · SimCLR · 1D ResNet · bootstrap CIs |
| [**SecondSite**](https://github.com/rigel08/xray-safety-audit) · X-ray safety audit | A pneumonia model with 0.991 AUC at home falls to 0.682 on X-rays from elsewhere, and its safety checks (ensembles, MC dropout, shift detection, referral) only partly notice. Includes two pre-registered experiments. | PyTorch · deep ensembles · calibration |
| [**PolypShift**](https://github.com/rigel08/polyp-segmentation) · polyp segmentation | A U-Net with 0.894 Dice on its home dataset scores 0.649–0.806 on three unseen ones, driven largely by small polyps. Near-duplicate frames grouped with ORB + RANSAC to block leakage; ONNX CPU demo. | PyTorch · U-Net · ONNX · Gradio |
| [**ShortcutCheck**](https://github.com/rigel08/pneumonia-xray-classifier) · pneumonia detection | 0.991 ROC-AUC over 5 seeds, but greying the image border drops specificity from 0.93 to 0.11–0.36: the model leans on more than the lungs. | PyTorch · ResNet18 · Grad-CAM |
| [**Careline**](https://github.com/rigel08/careline-voice-assistant) · clinic voice assistant | Voice-first clinic reception that books and cancels appointments, with a verified live demo. | Pipecat · ElevenLabs · Gemini · React · SQLite |

## Engineering

| Project | Highlights | Stack |
| --- | --- | --- |
| [**AI Recruiter OS**](https://github.com/rigel08/ai-recruiter-os) · [live](https://ai-recruiter-os-xi.vercel.app/?demo=1) | Ranks 200 resumes in about 2 seconds with explainable scores that cite the exact resume line. 323 passing tests. | Python · FastAPI · Docker |
| [**ViceClip**](https://github.com/rigel08/viceclip) | Turns hours of footage into finished 9:16 Shorts with three local AI models at zero API cost, on a crash-safe SQLite job queue. 260+ tests. | Python · Whisper · Qwen3-VL · FFmpeg |
| [**CHRONOS**](https://github.com/rigel08/chronos) · [live](https://chronos-atlas-phi.vercel.app/) | A 3D globe you travel through in time: 12,064 sourced territories of 1,637 polities from 3400 BCE to today at 60 fps. | TypeScript · React · deck.gl · Python |
| [**still.**](https://github.com/rigel08/still-app) · [live](https://still-app-ashen.vercel.app/) | Full-stack community app with real-time presence, server-enforced moderation and an audit log, tested end to end. | React · FastAPI · PostgreSQL |

More: [ArbAI](https://github.com/rigel08/arb-ai) · [MFA Auth App](https://github.com/rigel08/mfa-auth-app) · [FlowSpace](https://github.com/rigel08/flowspace-extension) · [Learning Path Generator](https://github.com/rigel08/learning-path-generator)

## Working with

**ML:** PyTorch · scikit-learn · LightGBM · SHAP · Grad-CAM · U-Net · 1D CNNs · calibration · external validation · bootstrap CIs
**Engineering:** Python · FastAPI · SQL · PostgreSQL · TypeScript · React · Docker · AWS · pytest

## Looking for

A **healthcare AI / ML research internship**: medical imaging, biosignals or clinical prediction.

---

[LinkedIn](https://www.linkedin.com/in/srihithrao)
