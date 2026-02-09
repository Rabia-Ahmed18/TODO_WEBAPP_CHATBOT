# TODO_WEBAPP_CHATBOT# Evolution of Todo — Phase III

## Full-Stack Web Application with AI Chatbot Integration

This repository contains **Phase III** of the *Hackathon II – Evolution of Todo* project. In this phase, the application is transformed into a **full-stack web application** with **AI chatbot integration**, enabling multi-user access, persistent storage, and intelligent task management.

The goal of Phase III is to evolve the in-memory console app from Phase I and the web app from Phase II into an interactive, AI-enhanced platform.

---

## Official Hackathon Specification

This implementation strictly follows the official Hackathon II Phase III specification document provided by the organizers:

**Hackathon Document (Phase III Requirements):**
[https://docs.google.com/document/d/1KHxeDNnqG9uew-rEabQc5H8u3VmEN3OaJ_A1ZVVr9vY/edit?tab=t.0](https://docs.google.com/document/d/1KHxeDNnqG9uew-rEabQc5H8u3VmEN3OaJ_A1ZVVr9vY/edit?tab=t.0)

All requirements, workflows, deliverables, and development constraints were strictly followed.

---

## Phase Objective

Upgrade the Todo system to a **full-stack web application** with the following capabilities:

* Multi-user authentication and management
* Persistent task storage using PostgreSQL
* RESTful API backend powered by FastAPI
* Frontend built using Next.js with responsive design
* AI chatbot integration for intelligent task suggestions, updates, and reminders
* Spec-driven development using Claude Code and Spec-Kit Plus

No manual coding is allowed beyond integrating AI-generated components from specifications.

---

## Implemented Features (Advanced Level)

### Core Full-Stack Features

* User registration and login
* Multi-user task management
* Create, read, update, delete tasks (CRUD)
* Task completion status and priority tagging
* Persistent storage in PostgreSQL
* API endpoints for frontend consumption

### AI Chatbot Integration

* Natural language interaction for task management
* Suggestions for overdue or high-priority tasks
* Conversational creation, updating, and deletion of tasks
* Spec-driven AI ensures consistent business logic

### Task Attributes

Each task contains:

* Title
* Description
* Completion status
* Unique ID
* Priority level
* Timestamps for creation and updates

---

## Spec-Driven Development Workflow

The Phase III workflow builds upon previous phases using the **Agentic Dev Stack**:

1. Write detailed feature specifications
2. Generate AI-driven implementation plans
3. Iteratively refine until correct output is achieved
4. Use Claude Code to generate backend, frontend, and chatbot code
5. Test integration between AI, frontend, and backend

Specification history is preserved in the repository for traceability.

---

## Technology Stack

| Component      | Technology               |
| -------------- | ------------------------ |
| Frontend       | Next.js, React.js        |
| Backend        | FastAPI                  |
| Database       | PostgreSQL               |
| AI Integration | Claude Code / Agentic AI |
| Spec Engine    | Spec-Kit Plus            |
| Authentication | JWT / OAuth2             |
| Deployment     | Docker / Vercel          |

---

## Project Structure

```
.
├── constitution/          # Project constitution files
├── specs/                 # Phase III specifications
├── history/               # Specification iteration history
├── backend/               # FastAPI backend code
│   ├── main.py            # API entry point
│   ├── models.py          # Database models
│   ├── services.py        # Business logic
│   └── routes/            # API route definitions
├── frontend/              # Next.js frontend code
│   ├── pages/             # Page components
│   ├── components/        # UI components
│   └── styles/            # Styling files
├── ai_chatbot/            # AI chatbot integration scripts
├── docker-compose.yml     # Local development setup
├── CLAUDE.md              # Claude Code instructions
└── README.md
```

---

## Application Capabilities

* Web-based multi-user Todo management
* Intelligent AI chatbot for natural language commands
* Persistent storage ensures data is never lost
* Full CRUD operations for tasks with advanced attributes
* Secure user authentication and session management

---

## Setup Instructions

### Requirements

* Node.js 20+ for Next.js frontend
* Python 3.13+ for FastAPI backend
* PostgreSQL 15+
* Docker & Docker Compose (optional but recommended)

### Installation

Clone the repository:

```bash
git clone <repo-url>
cd evolution-of-todo-phase3
```

#### Backend Setup

```bash
cd backend
uv sync
uv run python main.py
```

#### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

#### AI Chatbot Integration

Follow the instructions in `ai_chatbot/` to configure the AI endpoint for task management.

---

## Windows Users — WSL2 Setup (Required)

Windows users must use **WSL2** for Python backend:

```bash
wsl --install
wsl --set-default-version 2
wsl --install -d Ubuntu-22.04
```

Run backend commands inside Ubuntu WSL2.

---

## Deliverables Included

* Full-stack web application implementation
* AI chatbot scripts
* Backend and frontend code
* Specification history and constitution files
* Docker development setup
* Documentation for setup and usage

---

## Demonstration Checklist

* User registration/login
* Multi-user task management
* Task creation, viewing, updating, deletion
* AI chatbot for natural language commands
* Persistent storage verification
* Secure session management

---

## Learning Outcome of Phase III

By completing Phase III, developers gain expertise in:

* Full-stack web development (Next.js + FastAPI)
* Multi-user authentication and database integration
* AI-powered task automation
* Spec-driven full-stack development workflow
* Integration of frontend, backend, and AI systems

This phase prepares the project for **Phase IV: Kubernetes deployment and cloud-native architecture**.

---

## Next Phase Preview

Phase IV will introduce:

* Containerized deployment using Docker and Kubernetes
* Scalable cloud-native architecture
* Event-driven AI task updates
* CI/CD pipelines for automated deployment

---

## License

Educational project created for Hackathon II – Evolution of Todo.

---

## Author

Developed as part of the Evolution of Todo Hackathon submission.
