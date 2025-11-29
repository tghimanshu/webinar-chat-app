# Code Mentoring Webinar - How to Build a Chat Web App

![How to build a Chat Web App](banner.jpg)

## Purpose
This repository serves as the codebase for the "How to Build a Chat Web App" webinar series by Code Mentoring. It is designed as an educational project to teach full-stack web development using TypeScript, React, Node.js (Express), and SQLite.

As the webinar series progresses, this repository will evolve from a skeleton structure into a fully functional chat application, providing checkpoints for learners to follow along.

## Repository Structure
The project is organized as a monorepo using Lerna, containing two main packages:

*   **`packages/api`**: The backend REST API and WebSocket server.
    *   **Technology Stack**: Node.js, Express, WebSocket (ws), Sequelize (ORM), SQLite.
    *   **Responsibilities**: Handles user authentication, message storage, conversation management, and real-time communication.
*   **`packages/client`**: The frontend React application.
    *   **Technology Stack**: React, React Router, WebSocket (native).
    *   **Responsibilities**: Provides the user interface for logging in, viewing conversations, and sending/receiving messages.

## Prerequisites
Before you begin, ensure you have the following installed on your machine:

*   [Node.js](https://nodejs.org/) (Latest LTS version recommended)
*   [Yarn](https://classic.yarnpkg.com/en/docs/install) (Package manager)

## Setup
Follow these steps to set up the development environment:

1.  **Clone the Repository**:
    ```bash
    git clone <repository_url>
    cd <repository_directory>
    ```

2.  **Initialize the Project**:
    Install dependencies and link the packages using Lerna.
    ```bash
    yarn bootstrap
    ```

## Usage
Since this is an educational project that evolves over time, the usage depends on the current stage of the webinar.

### Development Mode
To start working on the project, you will typically run the API and Client in development mode.

*(Note: Specific commands to run the dev servers will be added as the `package.json` scripts are defined in future phases. For now, refer to the individual package directories.)*

### Current Phase: Skeleton
Currently, the project is in its initial skeleton phase.
*   `packages/api/src/index.ts` contains a placeholder log.
*   `packages/client/src/index.tsx` contains a placeholder log.

Refer to `FUTURE_PLAN.md` for the roadmap of features to be implemented.

## Webinar Info
The webinars are recorded. Video links will be provided for those who miss the live sessions.
*   **Registration**: [General Assembly Zoom Meeting](https://generalassembly.zoom.us/meeting/register/u5Qqf-2opjMo7D0agyVTtUB9e7CoJ4hdZw)

> **Note**: This is **NOT** a General Assembly event; they are kindly providing their Zoom platform.

## Contributing
This is an educational repository. Pull requests fitting the current lesson's scope are welcome, but please stick to the webinar's curriculum.
