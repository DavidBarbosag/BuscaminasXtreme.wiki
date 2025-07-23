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

<img width="1060" height="666" alt="ComponentDiagramImage" src="https://github.com/user-attachments/assets/6bb44d7f-35b1-4902-83d2-291debec855a" />

## Infrastructure Diagram

<img width="868" height="442" alt="image" src="https://github.com/user-attachments/assets/f5037032-f321-45fd-bf3a-be661cd4ba60" />



## Microservices Relationship

- The `client` (frontend) communicates with the other services.
- The `gameService` handles the game logic once a match starts.
- The `chatService` maintains WebSocket connections for real-time communication between players.

This separation allows each component to be independently scaled or modified depending on system load or project evolution.
