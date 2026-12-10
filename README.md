# Local 10 Fast Fingers

A self-hosted typing-speed trainer inspired by 10FastFingers: timed word tests, live correct/wrong feedback, and a history page with a WPM and accuracy progress chart.

![Type: Personal project](https://img.shields.io/badge/Type-Personal%20project-blue)
![Status: In use](https://img.shields.io/badge/Status-In%20use-brightgreen)
![Category: Dev Ops](https://img.shields.io/badge/Category-Dev%20Ops-purple)
![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Flask 3.0](https://img.shields.io/badge/Flask-3.0-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

![Local 10 Fast Fingers poster: typing test and test history screens](project_poster.png)

## 📚 Contents

- [Project Description](#project-description)
- [How it works](#operation)
- [Technology and engineering decisions](#technology)
- [Project structure](#structure)
- [File guide](#files)
- [Installation and setup](#setup)
- [Project photos](#photos)
- [Authors and contributions](#authors)
- [Future work](#future)

<a id="project-description"></a>
## 🎯 Project Description

A simple recreation of [10FastFingers](https://10fastfingers.com/) to train my typing. The app itself is nothing special: the interesting part is the **deployment**.

I used it to practise running real-world services on virtualisation platforms. It was **dockerised**, published on Docker Hub and deployed first on a **TrueNAS SCALE NAS**, then on a **Proxmox server with mirrored (redundant) NVMe disks**, in its own Docker container with a persistent database.

<a id="operation"></a>
## ⚙️ How It Works

1. **Log in** with a username only (no password). New usernames are created automatically.
2. **Choose a duration:** 1, 2, 5 or 10 minutes.
3. **Type.** The current word is highlighted and the next 20 words are shown. Press **Space** after each word: correct words turn **green**, wrong ones **red**.
4. **Results.** When the timer ends you see correct, wrong and total words, WPM and accuracy, and the result is saved.
5. **History.** A chart shows WPM and accuracy over time, with averages, best WPM and a table of every test.

| Stat | Formula |
| --- | --- |
| WPM | correct words ÷ minutes |
| Accuracy | correct words ÷ total words × 100 |
| Total words | correct + wrong |

<a id="technology"></a>
## 🛠️ Technology and Engineering Decisions

| Technology or component | Role in this build | What I personally did |
| --- | --- | --- |
| Flask 3.0 | Web server, routes, sessions | Wrote the login, test, result-saving and history routes |
| Flask-SQLAlchemy + SQLite | Stores users and test results | Defined the `User` and `TestResult` models |
| HTML/CSS/JavaScript templates | Test UI, timer, live word colouring | Built the four pages (login, dashboard, test, history) |
| Chart.js (CDN) | Progress chart on the history page | Plotted WPM and accuracy per test |
| Docker + Docker Compose | Packaging and deployment | Wrote the `Dockerfile` and compose file with a named volume |
| Docker Hub | Image distribution to the servers | Tagged and pushed the image, then pulled it on the NAS |
| TrueNAS SCALE → Proxmox (mirrored NVMe) | Always-on home hosting | Deployed the container with persistent storage on both platforms |

### 🔍 Engineering Spotlight: Persistent data in a container

**Why I used it:** a container is disposable. If the database lived inside it, every image update would wipe the whole typing history.

**Implementation:**
- Flask-SQLAlchemy writes the SQLite file to `/app/instance/typing_test.db`.
- The `Dockerfile` creates `instance/`, and [`docker-compose.yml`](docker-compose.yml) mounts a named volume (`typing-test-data`) on `/app/instance`.
- On the NAS, the same path is mapped to a host dataset (e.g. `/mnt/<pool>/configurations/typing-test/instance`), so the history survives container updates and restarts.

<a id="structure"></a>
## 🔧 Project Structure

```
Browser ──▶ Flask (app.py, port 5000)
              ├── /            login (username only, session cookie)
              ├── /dashboard   choose 1 / 2 / 5 / 10 minutes
              ├── /test/<s>    typing test (JS timer, word colouring)
              │     ├── GET  /get_words   → 1000 random words from the word list
              │     └── POST /save_result → TestResult row
              └── /history     results table + Chart.js progress chart
                         │
                         ▼
              SQLite (instance/typing_test.db) ◀── Docker volume / NAS dataset
```

<a id="files"></a>
## 📁 File Guide

| File or folder | Why open it? |
| --- | --- |
| [`app.py`](app.py) | Flask app: word list, database models and all routes |
| [`templates/test.html`](templates/test.html) | Typing test: timer, highlighting, WPM/accuracy calculation |
| [`templates/history.html`](templates/history.html) | Stats cards, progress chart and results table |
| [`templates/dashboard.html`](templates/dashboard.html) | Duration picker |
| [`templates/login.html`](templates/login.html) | Username login |
| [`Dockerfile`](Dockerfile) | Python 3.11-slim image |
| [`docker-compose.yml`](docker-compose.yml) | Service on port 5000 with the persistent volume |
| [`requirements.txt`](requirements.txt) | Flask, Flask-SQLAlchemy, Werkzeug |
| `media/` | Screenshots used in this README |
| `project_poster.png` | Project poster |

<a id="setup"></a>
## 🚀 Installation and Setup

**Requirements:** Python 3.11+ or Docker with Docker Compose.

1. **Prepare:**
   ```bash
   git clone https://github.com/lucahardonk/local_10_fast_fingers.git
   cd local_10_fast_fingers
   ```
2. **Configure:** nothing is required for a local test. For a real deployment, change `app.secret_key` in `app.py` and set `debug=False`.
3. **Run:**
   - Docker: `docker compose up -d --build`
   - Python: `python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && python app.py`
4. **Verify:** open `http://localhost:5000`, log in with any username and start a 1-minute test.

#### Deploying on a NAS / home server

```bash
# on the build machine
docker tag local_10_fast_fingers-typing-test:latest <dockerhub_user>/typing-test:latest
docker login && docker push <dockerhub_user>/typing-test:latest

# on the server
sudo mkdir -p /mnt/<pool>/configurations/typing-test/instance
sudo docker run -d --name typing-test-app -p 5000:5000 \
  -v /mnt/<pool>/configurations/typing-test/instance:/app/instance \
  --restart unless-stopped <dockerhub_user>/typing-test:latest
```

On TrueNAS SCALE the same settings go into **Install Custom App**: image `<dockerhub_user>/typing-test:latest`, port 5000 → 5000, and a host-path storage entry mounted on `/app/instance`.

**Troubleshooting:**
- History disappears after an update → the `/app/instance` volume or host path isn't mounted.
- Permission errors on the NAS folder → fix the dataset permissions or run the container with `--user $(id -u):$(id -g)`.
- Port 5000 already in use → map another host port, e.g. `-p 8080:5000`.

<a id="photos"></a>
## 🖼️ Project Photos

![Typing test screen with the highlighted current word and the next words](media/typing_test.png)

*The test screen: timer and live counters at the top, the current word highlighted, and the input box below.*

![Test history page with stats cards, WPM/accuracy chart and results table](media/test_history.png)

*The history page: average and best WPM, average accuracy, number of tests, the progress chart and every saved result.*

<a id="authors"></a>
## 👤 Authors and Contributions

- **Luca Hardonk** built the app, containerised it and deployed it on his TrueNAS and Proxmox servers.
- The idea and test format are inspired by [10FastFingers](https://10fastfingers.com/).

<a id="future"></a>
## 🔭 Future Work

- **What I'd add:** an Italian word list (or a language selector) and per-word error statistics, to train the words I get wrong most often.
- **What I'd do differently:** move the secret key and debug flag to environment variables instead of hard-coding them in `app.py`, so the same image is safe to deploy anywhere.
