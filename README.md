<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" width="100%" alt="Gangadhar Singh. Cloud, DevOps and AI systems. I ship systems, watch them run, and write down exactly where they break.">
</picture>

**Cloud, DevOps and AI systems.** I am a final-year B.Tech student (Computer Science, Cloud Computing) at GLA University and President of its Cloud Club. I build things, deploy them and keep them running. Twelve of my projects are live right now, and every one below links to the running app and to its source.

[**Portfolio**](https://gangadharsingh.me/) &nbsp;·&nbsp; [Résumé](https://gangadharsingh.me/resume/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/gangadhar17) &nbsp;·&nbsp; [LeetCode](https://leetcode.com/u/Gangadhar_cs23/) &nbsp;·&nbsp; [Codeforces](https://codeforces.com/profile/gangadhar_017) &nbsp;·&nbsp; [Email](mailto:gangadhar000017@gmail.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.png">
  <img src="assets/stats-light.png" width="100%" alt="12 projects live right now. 9 cloud certifications from four vendors. 554 LeetCode problems solved. LeetCode contest rating 1726, top 12.4%.">
</picture>

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://frontend-sigma-one-0hshbxb8vj.vercel.app/"><img src="assets/vigilops.webp" width="100%" alt="VigilOps overview: incidents, security findings, approvals and live request charts"></a>
      <h3>VigilOps</h3>
      <p>Monitoring, incidents, security checks and approved fixes in one console. Eight containers from one <code>docker compose up</code>, and an audit log that PostgreSQL refuses to edit.</p>
      <p><sub>FastAPI · React · PostgreSQL · Prometheus · Alertmanager · Docker Compose</sub></p>
      <p><a href="https://frontend-sigma-one-0hshbxb8vj.vercel.app/"><b>Live</b></a> &nbsp;·&nbsp; <a href="https://github.com/Gangadhar017/VigilOps">Source</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Gangadhar017/SLM-agent-Lab">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/slm-agent-lab-dark.png">
          <img src="assets/slm-agent-lab-light.png" width="100%" alt="SLM-Agent Lab results: Granite 350M is 58.0% correct and Qwen 0.5B 31.3%, with most failures in planning; 8-bit quantisation keeps accuracy and 4-bit falls to 20.7%">
        </picture>
      </a>
      <h3>SLM-Agent Lab</h3>
      <p>How small can a tool-calling AI agent get before it breaks, and where? An evaluation harness with 300 exact-answer tasks, a failure label for every wrong answer, a LoRA sweep and a quantisation study. Run on a laptop CPU.</p>
      <p><sub>Python · PyTorch · Hugging Face Transformers · PEFT / LoRA · llama.cpp</sub></p>
      <p><a href="https://github.com/Gangadhar017/SLM-agent-Lab"><b>Write-up and source</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://gangadhar017.github.io/Katori-Food-Waste-Management/"><img src="assets/katori.webp" width="100%" alt="Katori manager overview: waste per plate, forecast error, and the share of cooked food left in the pots before and after the cook sheet"></a>
      <h3>Katori</h3>
      <p>Food-waste forecasting for hostel messes. It predicts the head count for every meal, turns that into kilograms per dish, and runs the serving queue on live tokens. A model is promoted only if it beats a naive baseline in a walk-forward backtest: 8.9 residents off per sitting against 42.1. The demo hostel is simulated; the scores are real. 36 tests.</p>
      <p><sub>FastAPI · scikit-learn · pandas · React · TypeScript · Docker · GitHub Actions</sub></p>
      <p><a href="https://gangadhar017.github.io/Katori-Food-Waste-Management/"><b>Live</b></a> &nbsp;·&nbsp; <a href="https://github.com/Gangadhar017/Katori-Food-Waste-Management">Source</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://transitops-1xru.onrender.com/"><img src="assets/transitops.webp" width="100%" alt="TransitOps dashboard with fleet status, alerts and revenue"></a>
      <h3>TransitOps</h3>
      <p>A fleet platform that refuses bad dispatches: a vehicle in the workshop, an expired licence or cargo over capacity is turned down inside the database transaction. 37 of 37 end-to-end tests, run in CI.</p>
      <p><sub>React · Node.js · Express · PostgreSQL · Prisma · GitHub Actions</sub></p>
      <p><a href="https://transitops-1xru.onrender.com/"><b>Live</b></a> &nbsp;·&nbsp; <a href="https://github.com/Gangadhar017/TransitOps">Source</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://dealflow360-t22l.onrender.com/"><img src="assets/dealflow360.webp" width="100%" alt="DealFlow360 sign-in page with one-click demo roles"></a>
      <h3>DealFlow360</h3>
      <p>Quote-to-cash sales operations. Every quotation gets a discount-risk score and is routed for approval on its own. 28 tables, 60+ endpoints and a 41-step end-to-end run.</p>
      <p><sub>Node.js · Express · SQLite · React · JWT · PDFKit</sub></p>
      <p><a href="https://dealflow360-t22l.onrender.com/"><b>Live</b></a> &nbsp;·&nbsp; <a href="https://github.com/Gangadhar017/DealFlow-v1">Source</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://gangadhar017.github.io/Chaska-Food-Delivery/"><img src="assets/chaska.webp" width="100%" alt="Chaska home page with a search box, cuisine shortcuts and food photographs"></a>
      <h3>Chaska</h3>
      <p>Food ordering from the restaurant list to the rider at your door. One API core runs on Express with SQLite or entirely in the browser, which is how the demo works with no server. 43 tests.</p>
      <p><sub>React 19 · TanStack Query · Tailwind CSS 4 · Express 5 · SQLite</sub></p>
      <p><a href="https://gangadhar017.github.io/Chaska-Food-Delivery/"><b>Live</b></a> &nbsp;·&nbsp; <a href="https://github.com/Gangadhar017/Chaska-Food-Delivery">Source</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://leaveguarai.vercel.app/"><img src="assets/leafguard.webp" width="100%" alt="LeafGuard AI result: a tomato leaf classified with its confidence and care advice"></a>
      <h3>LeafGuard AI</h3>
      <p>A leaf photo in; a diagnosis and a treatment out. Classical computer vision feeding a Random Forest: 80.34% test accuracy on nine classes and 36.9 ms per prediction on a CPU.</p>
      <p><sub>FastAPI · OpenCV · scikit-learn · React · MongoDB · Docker Compose</sub></p>
      <p><a href="https://leaveguarai.vercel.app/"><b>Live</b></a> &nbsp;·&nbsp; <a href="https://github.com/Gangadhar017/LeaveGuard-AI">Source</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://gangadhar017.github.io/Balcony-Movie-Streaming/"><img src="assets/balcony.webp" width="100%" alt="Balcony home page: the featured film His Girl Friday with a Resume button, above a Continue watching row"></a>
      <h3>Balcony</h3>
      <p>A streaming app where everything on screen actually plays: 52 films and 8 shows that are public domain or openly licensed, streamed from the Internet Archive. Profiles, a list, and a player that resumes and rolls on to the next episode. 28 tests.</p>
      <p><sub>React 19 · TanStack Query · Tailwind CSS 4 · Express 5 · SQLite</sub></p>
      <p><a href="https://gangadhar017.github.io/Balcony-Movie-Streaming/"><b>Live</b></a> &nbsp;·&nbsp; <a href="https://github.com/Gangadhar017/Balcony-Movie-Streaming">Source</a></p>
    </td>
  </tr>
</table>

### Also live

| Project | What it is | Built with | |
|---|---|---|---|
| **TAG Coding Platform** | A code judge and a live interview room in one: a real compile-and-judge loop, and rooms with a shared editor, audio and video over WebRTC | React, Node.js, MongoDB, Socket.IO, WebRTC, Docker | [Live](https://tag-coding-platform1.onrender.com/) · [Source](https://github.com/Gangadhar017/TAG-CODING-PLATFORM) |
| **Zenith PM** | Project management with live Kanban boards, shared cursors and Gemini tools | Next.js 15, Express, Prisma, PostgreSQL, Socket.io | [Live](https://zenith-project-management.vercel.app/) · [Source](https://github.com/Gangadhar017/Zenith-Project-Management) |
| **NebulaStream** | Video transcoding driven by a queue and an FFmpeg worker, with progress streamed to the page | React, Express, BullMQ, Redis, MongoDB, FFmpeg | [Live](https://nebulastream-alpha.vercel.app/) · [Source](https://github.com/Gangadhar017/NebulaStream-video-processing-system) |
| **SatQuery AI** | Plain-language questions over satellite imagery, for a Smart India Hackathon problem statement from ISRO / SAC | React 19, Leaflet, FastAPI, rasterio | [Live](https://gangadhar017.github.io/Lunar_circle/) · [Source](https://github.com/Gangadhar017/Lunar_circle) |
| **Juris** | Legal research and drafting for Indian law. Team of three; my part was the backend and the deployment | FastAPI, LangChain, Gemini, React, pgvector | [Live](https://botjuris-six.vercel.app/) · [Source](https://github.com/raiyashu2004/Juris) |

Services on Render's free tier sleep when idle, so the first load can take up to a minute.

## Certifications

<table>
  <tr><td><b>Microsoft Certified</b></td><td>DevOps Engineer Expert · Azure Developer Associate · Azure Fundamentals</td></tr>
  <tr><td><b>Oracle Cloud (OCI 2025)</b></td><td>DevOps Professional · Architect Associate · Foundations Associate</td></tr>
  <tr><td><b>AWS</b></td><td>Cloud Foundations · Serverless Computing</td></tr>
  <tr><td><b>Google Cloud</b></td><td>Google Cloud Fundamentals</td></tr>
</table>

## Toolbox

<table>
  <tr><td><b>Cloud and infrastructure</b></td><td>AWS, Azure, Google Cloud, Oracle Cloud, Docker, Kubernetes, Terraform, Linux, Bash</td></tr>
  <tr><td><b>Delivery and observability</b></td><td>GitHub Actions, Jenkins, SonarQube, Trivy, Prometheus, Alertmanager, Grafana</td></tr>
  <tr><td><b>Backend and data</b></td><td>FastAPI, Node.js and Express, Spring Boot, PostgreSQL, MongoDB, SQLite, Redis, Prisma</td></tr>
  <tr><td><b>Frontend</b></td><td>React, Next.js, Vite, Tailwind CSS</td></tr>
  <tr><td><b>AI</b></td><td>PyTorch, Hugging Face Transformers, LoRA, LLM evaluation, Gemini API, Azure AI Services</td></tr>
  <tr><td><b>Languages</b></td><td>Java, Python, JavaScript, TypeScript, SQL, C++</td></tr>
</table>

## How I work

- **Tested.** If a rule matters, a test proves it. The numbers in each README sit next to the command that reproduces them.
- **Observable.** I build the instrument panel with the system: metrics, alerts, progress streams, step-by-step logs.
- **Honest.** My write-ups say what is not built, what is simulated and what did not work.

Outside the code I run workshops: more than 300 students so far, on cloud, DevOps and containers.

<sub>The full picture, with live status checks for every deployment, is at <a href="https://gangadharsingh.me/">gangadharsingh.me</a>.</sub>
