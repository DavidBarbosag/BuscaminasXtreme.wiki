# Project Structure

This project is developed with a microservices-based architecture to achieve scalability, maintainability, and high availability.

## Main Microservices

### gameService
Handles the core game logic:
- Board generation and mine placement.
- Turn management, player movements, and actions.
- Game state updates and synchronization.

### chatService
Provides real-time communication between players:
- WebSocket-based messaging system.
- Allows players to chat inside game rooms or lobbies.
- Each game room has an isolated chat channel.
- Ensures low-latency delivery and message broadcasting.

### ClientService
Provide de User Interface.
- Manage the conections between services.

## Component Diagram

![ComponentDiagramImage](https://github.com/user-attachments/assets/fe9cb7af-9f3f-41d2-beb2-00346cc59542)

## Microservices Relationship

- The `client` (frontend) communicates with the other services.
- The `gameService` handles the game logic once a match starts.
- The `chatService` maintains WebSocket connections for real-time communication between players.

This separation allows each component to be independently scaled or modified depending on system load or project evolution.
