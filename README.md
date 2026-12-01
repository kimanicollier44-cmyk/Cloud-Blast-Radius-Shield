<div align="center">

<img src="assets/cover.png" alt="Cloud Blast Radius Shield cover" width="100%"/>

# 🛡️ Cloud-Blast-Radius-Shield

**Keep one leaked credential from turning into a cloud-wide incident.** 🔐☁️💥

![Node.js](https://img.shields.io/badge/Node.js-20-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![npm](https://img.shields.io/badge/npm-ci%20--only%3Dproduction-CB3837?style=for-the-badge&logo=npm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-node%3A20--alpine-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Alpine](https://img.shields.io/badge/Alpine_Linux-Base_Image-0D597F?style=for-the-badge&logo=alpinelinux&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Secret_Scan-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-State_Protected-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Python](https://img.shields.io/badge/Python-venv_ignored-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Mermaid](https://img.shields.io/badge/Docs-Mermaid-FF3670?style=for-the-badge&logo=mermaid&logoColor=white)
![Port](https://img.shields.io/badge/Port-8080-success?style=for-the-badge&logo=serverfault&logoColor=white)

[📖 About](#-what-is-this-about) •
[⚙️ What it does](#️-what-does-this-do) •
[🪜 How it works](#-how-does-this-work-step-by-step) •
[📋 Requirements](#-requirements) •
[👥 Audience](#-who-is-this-for) •
[🚀 Install](#-how-to-install) •
[🗺️ Diagrams](#️-flow-diagrams-per-script) •
[🌳 Structure](#-full-project-structure)

</div>

---

## 📖 What is this about?

☁️ In the cloud, **one leaked key can expose everything it can reach**. That reach is the **blast radius** 💥.

**Cloud-Blast-Radius-Shield** is a small, security-first project that makes that radius smaller with three layers:

| Layer | 🧩 Piece | 🎯 Purpose |
|:--:|---|---|
| 1️⃣ | 🚪 `proxy-gateway/` (Node.js service) | A gateway that sits in front of your cloud calls, so apps talk to the gateway and never hold broad cloud credentials directly |
| 2️⃣ | 🔍 `.github/workflows/secret-scan.yml` | A CI workflow that scans every change for secrets before they land |
| 3️⃣ | 🙈 `.gitignore` | Rules that keep `.env` files, keys and Terraform state out of git |

> 🍴 This repository is a fork of `sarasanner33-create/Cloud-Blast-Radius-Shield`.

---

## ⚙️ What does this do?

- 🚪 **Runs a proxy gateway** in a hardened Alpine container, listening on port **`8080`** 🔌
- 🔍 **Scans for secrets** automatically in GitHub Actions 🤖
- 🙈 **Blocks sensitive files from git**:
  - 🔑 `.env`, `.env.*` (but keeps `!.env.example` ✅ so a safe template stays committed)
  - 🪪 `*.pem`, `*.key`, `service-account*.json`
  - 🏗️ Terraform: `.terraform/`, `*.tfstate`, `*.tfstate.*`, `*.tfvars`
  - 📦 `node_modules/`, `__pycache__/`, `venv/`
- 📦 **Ships production-only dependencies** (`npm ci --only=production`) to keep the image small and the attack surface low 🪶

---

## 🪜 How does this work? (step by step)

1. 🧑‍💻 **You configure**: copy `proxy-gateway/.env.example` to `.env` and fill in your real values (the real `.env` is git-ignored 🙈).
2. 🙈 **Git protects you**: `.gitignore` stops secrets, keys and Terraform state from being committed.
3. 🔍 **CI double-checks**: on push or pull request, `secret-scan.yml` scans the code. A finding fails the check ❌ so it can't merge unnoticed.
4. 🐳 **Docker builds**: the `Dockerfile` starts from `node:20-alpine`, copies `package*.json`, runs `npm ci --only=production`, then copies `server.js`.
5. 🚀 **Container starts**: `npm start` launches the gateway on port `8080`.
6. 🚪 **Traffic flows through the gateway**: apps call the gateway, and the gateway holds and limits the credentials. A compromised app can't reach the whole cloud 🛑💥.

---

## 📋 Requirements

| 🧰 Requirement | 📌 Version / Note | Needed for |
|---|---|---|
| 🟢 Node.js | **20.x** | Running locally |
| 📦 npm | Bundled with Node 20 | Installing dependencies |
| 🐳 Docker | Recent Engine / Desktop | Container build and run |
| 🌿 Git | Any recent | Cloning |
| 🐙 GitHub account | Actions enabled | Secret-scan workflow |
| 🔑 `.env` file | From `.env.example` | Gateway configuration |
| 🏗️ Terraform *(optional)* | Any | Only if you manage infra here |
| 🐍 Python *(optional)* | 3.x | Only if you add Python tooling (`venv/` is ignored) |

---

## 👥 Who is this for?

- 🧑‍💻 **Developers** who don't want to commit a key by accident 😅
- ☁️ **Cloud / DevOps engineers** who want to limit credential exposure
- 🛡️ **Security engineers & SecOps teams** who want a secret-scan gate in CI
- 🏗️ **Terraform users** who must keep state files and `.tfvars` private
- 🎓 **Students & learners** studying cloud security and least privilege 📚
- 🚀 **Small teams and startups** that want guardrails without heavy tooling

## ⚔️ Who is this against?

This project defends **against threats**, not against people 🤝:

- 🕵️ **Attackers** who harvest secrets from public repos 🤖
- 🧟 **Compromised apps or dependencies** that try to move through your cloud 🌐
- 🙈 **Accidental leaks** such as a pushed `.env`, `.pem` or `service-account.json` 🤦
- 📂 **Exposed Terraform state** that reveals infrastructure and secrets 🏗️
- 💥 **Lateral movement and large blast radius** after a single credential is stolen

---

## 📍 Where to install this?

| 📍 Location | ✅ Good for |
|---|---|
| 💻 **Your local machine** | Development and testing |
| 🐳 **Any Docker host** (VM, server, Raspberry Pi 🍓) | Simple deployments |
| ☁️ **Cloud container platforms** (AWS ECS/Fargate, Google Cloud Run, Azure Container Apps) | Production, placing the gateway between apps and cloud APIs |
| ☸️ **Kubernetes** | Run it as a Deployment or sidecar (you'd add the manifests) |
| 🐙 **GitHub** | The secret-scan workflow lives in `.github/workflows/` and runs on GitHub-hosted runners |

---

## 🚀 How to install

### 1️⃣ Clone 📥

```bash
git clone https://github.com/<your-username>/Cloud-Blast-Radius-Shield.git
cd Cloud-Blast-Radius-Shield
```

### 2️⃣ Configure 🔑

```bash
cd proxy-gateway
cp .env.example .env
# ✏️ edit .env with your real values (never commit it!)
```

### 3️⃣ Option A: Run with Node 🟢

```bash
npm ci
npm start          # 🚀 http://localhost:8080
```

### 3️⃣ Option B: Run with Docker 🐳

The Dockerfile copies `package*.json` and `server.js`, so use `proxy-gateway/` as the build context:

```bash
# from the repo root
docker build -t cloud-blast-radius-shield -f Dockerfile proxy-gateway
docker run -d --name shield -p 8080:8080 --env-file proxy-gateway/.env cloud-blast-radius-shield
```

### 4️⃣ Enable the secret scan 🔍

Push to GitHub. The workflow in `.github/workflows/secret-scan.yml` runs on its own 🤖. Check the **Actions** tab ✅.

---

## 🗺️ Flow diagrams (per script)

### 🔍 `.github/workflows/secret-scan.yml`: CI secret scan

```mermaid
flowchart TD
    A([👨‍💻 Push / Pull Request]) --> B[🤖 GitHub Actions triggers<br/>secret-scan.yml]
    B --> C[📥 Checkout repository]
    C --> D[🔍 Scan files and history<br/>for secrets]
    D --> E{🔑 Secret found?}
    E -- ✅ No --> F[🟢 Check passes]
    E -- ❌ Yes --> G[🔴 Check fails]
    G --> H[🔔 Developer notified]
    H --> I[🧹 Remove and rotate secret]
    I --> A
    F --> J([🎉 Safe to merge])
```

### 🐳 `Dockerfile`: container build

```mermaid
flowchart TD
    A([🐳 docker build]) --> B[🏔️ FROM node:20-alpine]
    B --> C[📁 WORKDIR /app]
    C --> D[📄 COPY package*.json ./]
    D --> E[📦 RUN npm ci --only=production]
    E --> F[🧾 COPY server.js ./]
    F --> G[🔌 EXPOSE 8080]
    G --> H[🚀 CMD npm start]
    H --> I([✅ Image ready])
```

### 🚪 `proxy-gateway/server.js`: gateway runtime

```mermaid
flowchart LR
    A([📱 Client / App]) -->|HTTP request| B[🚪 Proxy Gateway :8080]
    B --> C[⚙️ Load config from .env]
    C --> D{🛡️ Request allowed?}
    D -- ❌ No --> E[🚫 Reject]
    D -- ✅ Yes --> F[🔐 Attach scoped credentials]
    F --> G[☁️ Cloud API]
    G --> H[📬 Response]
    H --> B
    B --> A
```

### 🔑 `proxy-gateway/.env.example`: configuration template

```mermaid
flowchart LR
    A[📄 .env.example<br/>✅ committed] -->|cp| B[🔑 .env<br/>🙈 git-ignored]
    B --> C[✏️ Fill real values]
    C --> D[🚪 server.js reads config]
    B -.->|❌ blocked by .gitignore| E[(🐙 GitHub)]
```

### 📦 `proxy-gateway/package.json`: dependencies and scripts

```mermaid
flowchart LR
    A[📦 package.json] --> B[▶️ npm start]
    A --> C[📥 npm ci --only=production]
    C --> D[(📁 node_modules<br/>🙈 git-ignored)]
    B --> E[🚪 Runs server.js]
```

### 🙈 `.gitignore`: what stays out of git

```mermaid
flowchart TD
    A([📂 git add / commit]) --> B{🙈 Matches .gitignore?}
    B -- ✅ Yes --> C[🚫 Ignored]
    B -- ❌ No --> D[📝 Tracked]
    C --> C1[🔑 .env · .env.*<br/>✅ except .env.example]
    C --> C2[🪪 *.pem · *.key<br/>service-account*.json]
    C --> C3[🏗️ terraform/.terraform/<br/>*.tfstate · *.tfvars]
    C --> C4[📦 node_modules/<br/>__pycache__/ · venv/]
```

### 🔄 End-to-end overview

```mermaid
flowchart LR
    A[👨‍💻 Dev] --> B[🙈 .gitignore]
    B --> C[🐙 GitHub]
    C --> D[🔍 secret-scan.yml]
    D --> E[🐳 Dockerfile]
    E --> F[🚪 Proxy Gateway]
    F --> G[☁️ Cloud]
```

---

## 🌳 Full project structure

```text
📦 Cloud-Blast-Radius-Shield/
├── 🖼️ assets/
│   └── 🎨 cover.png                  # README cover image
├── 🐙 .github/
│   └── ⚙️ workflows/
│       └── 🔍 secret-scan.yml        # CI secret scanning
├── 🚪 proxy-gateway/
│   ├── 🔑 .env.example               # config template (safe to commit)
│   ├── 📦 package.json               # dependencies and npm scripts
│   └── 🟢 server.js                  # gateway entrypoint (copied by Dockerfile)
├── 🙈 .gitignore                     # secrets, Terraform, deps
├── 🐳 Dockerfile                     # node:20-alpine, port 8080
└── 📖 README.md                      # you are here
```

```mermaid
graph TD
    R[📦 Cloud-Blast-Radius-Shield] --> AS[🖼️ assets]
    R --> GH[🐙 .github]
    R --> PG[🚪 proxy-gateway]
    R --> GI[🙈 .gitignore]
    R --> DF[🐳 Dockerfile]
    R --> RM[📖 README.md]
    AS --> CP[🎨 cover.png]
    GH --> WF[⚙️ workflows]
    WF --> SS[🔍 secret-scan.yml]
    PG --> EX[🔑 .env.example]
    PG --> PJ[📦 package.json]
    PG --> SV[🟢 server.js]
```

---

## 🔒 Security notes

- 🚨 **Never commit real secrets.** If one leaks, **rotate it immediately** 🔄. Deleting it from git history is not enough.
- 🧪 Keep `.env.example` free of real values ✅
- 🪪 Give every credential the **least privilege** it needs 🎯
- 🔁 Rotate keys on a schedule ⏰

## 🤝 Contributing

1. 🍴 Fork the repo
2. 🌿 Create a branch: `git checkout -b feature/my-feature`
3. 💾 Commit your changes
4. 📤 Push and open a Pull Request 🎉

## 📜 License

📄 Add a `LICENSE` file to state the license (none was visible in the repository).

---

<div align="center">

Made with ❤️ and 🔐 to keep your **blast radius** small 💥➡️🔹

⭐ **Star this repo if it helps you!** ⭐

</div>
