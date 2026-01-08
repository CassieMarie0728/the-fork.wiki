<img width="1116" height="432" alt="overview-image-one" src="https://github.com/user-attachments/assets/5d3ccb11-9e80-466b-8979-363e0998fed2" />


# **Overview**

## **Introduction**

Ever wondered what life would be like if you'd made a different choice? The Fork lets you explore that "road not taken" through a unique AI-powered chat experience. Dive into a single-session conversation with an alternate-reality version of yourself and confront the potential consequences of a pivotal life decision.

## **Description**

The Fork is a full-stack chat application designed for ephemeral introspection. It allows users to engage in a one-time conversation with an AI persona that simulates an alternate version of themselves, based on a user-defined "fork statement" representing a major life decision. The application prioritizes a raw, unfiltered experience by eschewing persistent data storage. 

Key features include:
* Alternate-Self Chat: Converse with an AI that embodies the persona of you had you made a different life choice.
* Ephemeral Sessions: Conversations are not saved, promoting immediate and unfiltered engagement.
* Intensity Modes: Choose from Mild, Savage, or Brutal intensity levels to shape the AI's tone and directness.
* Dynamic Style Adaptation: The AI adapts its writing style to mirror the user's, enhancing realism.
* Safety Mechanisms: Built-in safety checks mitigate the risk of harmful or inappropriate content.


<img width="649" height="404" alt="image" src="https://github.com/user-attachments/assets/84236cc5-244d-447d-b086-d6a0a56800a7" />


## **Architecture**

The Fork employs a modern full-stack architecture with a clear separation of concerns:
* Frontend (React): Provides the user interface for inputting the fork statement, selecting intensity, and engaging in the chat. Key components include `ForkSetup.js`, `ChatWindow.js`, and `ForkSummaryBar.js`.
* Backend (FastAPI): Orchestrates the AI interaction, receives user input, formulates prompts for the LLM, processes the LLM's response, and returns it to the frontend. The core endpoint is `/api/chat`.
* LLM Integration: Leverages a Language Model (LLM) via the `emergentintegrations` library to generate the alternate-self responses. The system message is carefully crafted to define the AI's persona and behavior.
* Docker Containerization: Ensures consistent deployment across various environments using Docker and Docker Compose.
* Testing: Comprehensive testing is implemented at both the frontend (Playwright) and backend (pytest) levels.
* CI/CD: GitHub Actions automate the build, test, and deployment processes.

## **Usage Instructions**

To get The Fork up and running, follow these steps:
1. Prerequisites: Ensure you have Node.js 18+, Python 3.11+, and optionally Docker and MongoDB installed.
2. Local Development (Recommended):
   * Navigate to the `backend` directory and follow the instructions in `QUICKSTART.md` to set up the backend, including installing dependencies, configuring environment variables (specifically `EMERGENT_LLM_KEY`), and running the server.
   * Navigate to the `frontend` directory and follow the instructions in `QUICKSTART.md` to set up the frontend, including installing dependencies and running the development server.
   * Optionally, set up MongoDB locally if you're not using Docker.
3. Docker Compose (Quick Start):
   * From the project root, run `docker-compose up --build` to start all services (frontend, backend, MongoDB) in containers.
4. Access the Application:
   * Frontend: `http://localhost:3000`
   * Backend API: `http://localhost:8000`
   * API Docs: `http://localhost:8000/api/docs`

Refer to `QUICKSTART.md` and `DOCKER_GUIDE.md` for detailed instructions and troubleshooting tips.