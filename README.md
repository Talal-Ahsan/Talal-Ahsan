<h1 align="center">Talal Ahsan</h1>
<p align="center"><strong>Full-Stack Development · Applied AI</strong><br>Final-year BS Computer Science · COMSATS University Islamabad</p>
<p align="center"><a href="https://www.linkedin.com/in/talal-a-552171137/">Connect on LinkedIn</a></p>

## Sehat Sync

**AI-Powered Healthcare Triage & Telemedicine Platform**  
*Final-Year Capstone · COMSATS University Islamabad*

Sehat Sync is an end-to-end digital healthcare platform that bridges the gap between early disease risk identification and specialist care through explainable AI, bilingual accessibility, and real-time teleconsultation.

I co-developed Sehat Sync as part of a two-person team. We worked across the full stack, from frontend architecture and backend services to AI inference and real-time communication.

### Engineering Highlights

- **Explainable AI & Predictive Healthcare** — PyTorch-based risk assessment for cardiovascular disease, hypertension, and diabetes, with SHAP-powered explanations and automated triage.
- **Capstone model evaluation** - Co-developed and integrated PyTorch neural networks using CDC NHANES data from 21,399 adults. Held-out test ROC-AUC: **0.892** for diabetes, **0.834** for cardiovascular disease, and **0.815** for hypertension. These are capstone evaluation results, not clinical validation.
- **Bilingual & Voice-Enabled Accessibility** — English and Urdu symptom intake with speech recognition, designed to reduce linguistic barriers to healthcare access.
- **Real-Time Telemedicine** — Browser-based video consultations powered by WebRTC and Socket.IO, integrated with specialist matching, appointment scheduling, and digital prescriptions.
- **Clinical Decision Support** — AI-assisted clinical documentation and medication explanations with physician oversight and approval.
- **Resilient System Architecture** — Decoupled AI inference services, rule-based fallback mechanisms, retry-safe appointment booking, and offline synchronization.
- **Security & Privacy** — Role-based access control across four dedicated portals, JWT authentication, multi-factor authentication, and privacy-preserving healthcare analytics.

### Tech Stack

- **Frontend:** React.js · Vite · Tailwind CSS
- **Backend:** Node.js · Express.js · MongoDB
- **AI & ML:** Python · PyTorch · FastAPI · SHAP
- **Real-Time Communication:** WebRTC · Socket.IO
- **Security:** JWT · bcrypt · TOTP MFA

---

**🏆 Selected for the COMSATS Projects & Career Expo — December 22, 2026**


## Featured Work

| Project | What it is | Stack |
| :-- | :-- | :-- |
| **Sehat Sync** | Co-developed bilingual healthcare capstone. It connects symptom intake and explainable PyTorch risk estimates to appointment booking and WebRTC consultations. A separate rule-based fallback keeps the triage flow available when the FastAPI inference service is down. | React · Node.js · Express · MongoDB · Python · FastAPI · PyTorch · WebRTC · Socket.IO |
| **[StudyTrack](https://github.com/Talal-Ahsan/studytrack-devops)** | Academic tracker for students, courses, and assignments backed by MySQL. Jenkins brings up the Docker Compose stack and runs Selenium browser tests. Kubernetes manifests include readiness and liveness probes for the web service. | Node.js · Express · MySQL · Jenkins · Selenium · Docker · Kubernetes |
| **FloodMap** | Grid-based flood simulation with a Windows GUI and a command-line edition. It checks OpenMP results against a serial baseline and compares scheduling policies, thread counts, and chunk sizes on synthetic rainfall scenarios. | C++17 · OpenMP · Windows |
