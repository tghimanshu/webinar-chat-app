# Future Plan: How to Build a Chat Web App

This document outlines the roadmap for completing the project, transitioning from the current Phase 1 (Skeleton) to a fully functional application.

## Phase 1: Skeleton (Completed)
- [x] Set up the monorepo structure with Lerna.
- [x] Initialize `packages/api` and `packages/client` with TypeScript configuration.
- [x] Create basic placeholder entry points.

## Phase 2: API & Node.js Fundamentals (Week 1)
**Goal**: Establish the backend foundation using Express and Sequelize.

### Tasks
1.  **Express Setup**:
    *   Initialize an Express server in `packages/api`.
    *   Configure middleware for JSON parsing and CORS.
2.  **Database Connection**:
    *   Set up Sequelize with SQLite.
    *   Create a database connection instance.
3.  **Models**:
    *   Create `User`, `Message`, and `Conversation` models.
    *   Define relationships:
        *   `User` has many `Message`s.
        *   `Conversation` has many `Message`s.
4.  **API Endpoints**:
    *   Implement `GET /conversations`: List all conversations.
    *   Implement `GET /conversations/:id/messages`: List messages in a conversation.

## Phase 3: React Frontend Fundamentals (Week 2)
**Goal**: Build the user interface and connect it to the API.

### Tasks
1.  **React Structure**:
    *   Set up the main `App` component.
    *   Configure `react-router` for navigation.
2.  **Components**:
    *   `Sidebar`: Display a list of conversations fetched from the API.
    *   `ChatWindow`: Display messages for the selected conversation.
    *   `MessageInput`: Form to type and send new messages.
3.  **API Integration**:
    *   Fetch conversations on mount.
    *   Fetch messages when a conversation is selected.
4.  **Styling**:
    *   Apply basic CSS or a library to make the UI presentable.

## Phase 4: Authentication & Security (Week 3)
**Goal**: Secure the application with user login and JWT authorization.

### Tasks
1.  **Backend Auth**:
    *   Implement `POST /login` endpoint.
    *   Verify credentials (password hashing).
    *   Generate and return a JSON Web Token (JWT).
    *   Create an authentication middleware to protect secure endpoints.
2.  **Frontend Auth**:
    *   Create a `Login` page.
    *   Store the received JWT (e.g., in localStorage).
    *   Attach the JWT to the `Authorization` header in all API requests.
    *   Redirect unauthenticated users to the login page.
3.  **Access Control**:
    *   Ensure users can only access conversations they are part of.

## Phase 5: Real-time Communication & Deployment (Week 4)
**Goal**: Enable real-time messaging and deploy the application.

### Tasks
1.  **WebSockets (Backend)**:
    *   Integrate a WebSocket server with the Express app.
    *   Broadcast new messages to connected clients in the relevant conversation.
2.  **WebSockets (Frontend)**:
    *   Connect to the WebSocket server on app start.
    *   Listen for incoming message events and update the UI instantly without reloading.
3.  **Deployment**:
    *   **API**: Deploy to a platform like Heroku or Render.
    *   **Client**: Deploy the static build to Netlify or Vercel.

## Future Enhancements (Post-Webinar)
-   **Group Chats**: Allow more than two users in a conversation.
-   **Rich Media**: Support sending images and files.
-   **Read Receipts**: Show when a message has been read.
-   **User Presence**: Show online/offline status.
