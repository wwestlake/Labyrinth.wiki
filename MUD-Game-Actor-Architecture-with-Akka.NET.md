# MUD Game Actor Architecture with Akka.NET

## Overview

In our MUD game, we use Akka.NET to implement a robust and scalable actor-based architecture. Actors in Akka.NET are lightweight entities that encapsulate state and behavior, communicating exclusively through asynchronous message passing. This architecture allows for high concurrency, fault tolerance, and scalability, which are essential in an interactive MUD environment.

## Actor Definition in MUD Context

### What is an Actor?

In the context of our MUD game, an **Actor** is a fundamental unit of computation that represents an entity capable of performing actions, making decisions, and communicating with other actors. Each actor is an independent, self-contained component with its own state and behavior, processing messages in a non-blocking, asynchronous manner.

### Basic Functions of an Actor

Every actor in the MUD system provides a set of basic functions:

1. **Receive Messages**: Handle incoming messages that dictate the actor's actions or provide information.
2. **Send Messages**: Communicate with other actors to request actions, share data, or synchronize state.
3. **Maintain State**: Hold private state that is not directly accessible to other actors, but can be modified based on received messages.
4. **Process Logic**: Perform actions based on internal logic, state, and received messages, including decision-making, computation, and interaction with game elements.
5. **Supervision**: Actors can supervise other actors, managing their lifecycle, handling errors, and defining restart strategies.

## Actor Types in the MUD System

### 1. NPCActor

**Role**: Represents non-player characters in the game. These characters can perform various roles such as merchants, quest givers, or generic inhabitants.

**Responsibilities**:
- Engage in dialogue with players.
- Provide quests, sell items, or offer services.
- React to the game environment and player actions.

### 2. HelpActor

**Role**: Provides assistance to players by answering questions or offering guidance.

**Responsibilities**:
- Respond to help commands and questions from players.
- Provide information about game mechanics, rules, or lore.
- Offer hints or directions based on player queries.

### 3. ModeratorActor

**Role**: Acts as an automated game moderator, enforcing rules and maintaining order.

**Responsibilities**:
- Monitor chat and player actions for rule violations.
- Issue warnings or temporary bans to players who violate rules.
- Report severe incidents to human moderators or Admin/Owner actors.

### 4. Admin/Owner Operated Actors

#### a. JailorActor

**Role**: Manages the in-game jail, handling players who are temporarily restricted.

**Responsibilities**:
- Place players in jail for infractions.
- Manage the duration of the jail term.
- Release players once their term is completed or under special conditions.

#### b. BuilderActor

**Role**: Constructs and modifies game environments based on commands from supervisors or owners.

**Responsibilities**:
- Create new rooms, areas, or objects within the game world.
- Modify existing environments based on game needs or player actions.
- Collaborate with other actors for coordinated building efforts.

#### c. AttackActor (Mobs/Monsters)

**Role**: Represents aggressive entities within the game that can attack players or other NPCs.

**Responsibilities**:
- Patrol designated areas and react to player presence.
- Engage in combat with players or other NPCs based on predefined behavior or triggers.
- Drop loot or rewards upon defeat.

### 5. SupervisorActor

**Role**: Manages a group of actors, overseeing their actions and handling their lifecycle.

**Responsibilities**:
- Assign tasks to subordinate actors (e.g., NPCActors, BuilderActors).
- Monitor progress and performance of assigned tasks.
- Handle failures, restarts, or escalations of issues as needed.

## Actor Communication System

Actors communicate exclusively through asynchronous message passing, ensuring loose coupling and high scalability. In a WebAPI context, Akka.NET will handle all inter-process communications, enabling different actors to interact seamlessly regardless of their physical location or the server they reside on.

### Communication Patterns

1. **One-to-One**: Direct communication between two actors (e.g., a player asking an NPCActor for a quest).
2. **One-to-Many**: A single actor sending a message to multiple actors (e.g., a SupervisorActor broadcasting a task update).
3. **Request-Response**: An actor sends a request and waits for a response (e.g., a HelpActor responding to a player's query).
4. **Publish-Subscribe**: Actors subscribe to specific events or messages (e.g., NPCActors listening for world state changes).

### Deployment Considerations

- **Server Context**: The actor system must run efficiently on a server within a WebAPI context, managing resources and ensuring responsive interactions.
- **Scalability**: The architecture must support scaling across multiple nodes, allowing the MUD to handle large numbers of concurrent players and NPCs.
- **Fault Tolerance**: Akka.NET's supervision strategies will be crucial for maintaining system stability, handling errors, and ensuring a seamless player experience.

## Conclusion

Using Akka.NET for MUD game development provides a powerful, scalable, and resilient architecture for managing complex NPC behaviors and interactions. By defining clear roles and responsibilities for different actor types and leveraging Akka.NET’s robust communication and supervision features, we can create a dynamic, engaging game world that responds adaptively to player actions and game events.
