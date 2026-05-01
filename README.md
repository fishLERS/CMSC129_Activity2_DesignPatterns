# ISKOMATCH

## App Summary  

**IskoMatch** is a UPV-exclusive dating application that goes beyond simple matching. Instead of immediately unlocking chat after a match, users must first work together to complete a cooperative challenge that tests compatibility, communication, and teamwork.

---

## App Features  

- Swipe-based matching system (left = reject, right = match)  
- Personalized user profiles (name, photo, hobbies, preferences, readiness scale)  
- Cooperative maze challenge required before chat unlock  
- Emoji-based communication system (⬆️⬇️⬅️➡️ ❗)  
- Real-time multiplayer interaction during the challenge  
- Retry system for failed attempts  
- Chat unlocks only after successful maze completion  
- Notification system for matches, invites, progress, and chat status  

---

## The Twist  

When two users match, they **cannot chat immediately**.

Instead, they must complete a **cooperative maze challenge**:

- One user is the **Player** (moves inside the maze)  
- One user is the **Guide** (sends emoji hints only)  
- The Guide can send **only 3 non-repeating emojis per attempt**  
- The Player must **interpret** the emojis and decide movements  
- No direct instructions — only inferred meaning  
- If successful → **Chat unlocks**  
- If failed → retry or lose the match  

---

# Design Pattern Implementations  

---

## 1. Creational Pattern  

### Name of Pattern  
**Factory Pattern**

### Concept in Conyo  
For this app, the **Factory Pattern** is used to create the maze challenge automatically.

Instead of manually setting up everything every time a match happens—like assigning roles, generating layouts, and setting positions—the factory handles all of that. So hindi mo na mano-mano gagawin yung setup every time. The factory centralizes the creation of the maze with different configurations like random layout, Player/Guide roles, and starting positions, so mas clean and organized yung system.

### Visual Diagram  

```mermaid
flowchart TD
subgraph Without_Factory["Without Factory Pattern"]
A[Match Created] --> B[Create Maze]
A --> C[Assign Roles Manually]
A --> D[Generate Layout]
end

subgraph With_Factory["With Factory Pattern"]
E[Match Created] --> F[MazeFactory]
F --> G[Assign Roles Automatically]
F --> H[Generate Random Layout]
F --> I[Return Maze Instance]
end
```

### Why it Works Nga  
Without Factory, mano-mano mo ise-set up yung maze every time, so paulit-ulit yung logic and mas prone sa errors like maling role assignment or wrong setup. Medyo kalat and mahirap i-maintain.

With Factory, centralized lahat ng creation logic. Automatic na ang role assignment and maze generation, so mas malinis yung code, mas scalable, and mas dali i-update if may bagong rules or changes sa maze mechanics.

### Pseudocode  

```
CLASS MazeFactory:
    FUNCTION generateMatchMaze(userA, userB):
        maze = new Maze()
        maze.assignPlayer(userA)
        maze.assignGuide(userB)
        maze.layout = generateRandomLayout()
        RETURN maze
maze = MazeFactory.generateMatchMaze(userA, userB)
```

---

## 2. Behavioral Pattern  

### Name of Pattern  
**Command Pattern**

### Concept in Conyo  
The **Command Pattern** is used in the maze gameplay.

The Player receives emoji hints and interprets them. Instead of directly executing movement, the Player first converts the decision into a command object like `MoveUpCommand` or `MoveLeftCommand`.

So instead na diretso galaw agad, ginagawang command muna yung action. Parang naka-wrap muna yung decision into an object before execution. This makes actions more structured, mas madaling i-track, and mas flexible if gusto mag-add ng features like undo or action history.

### Visual Diagram  

```mermaid
flowchart TD
subgraph Without_Command["Without Command Pattern"]
A[Guide Sends Emojis] --> B[Player Interprets]
B --> C[Direct Movement Execution]
C --> D[Maze Updates]
end

subgraph With_Command["With Command Pattern"]
E[Guide Sends Emojis] --> F[Player Interprets]
F --> G[Create Command Object]
G --> H[Execute Command]
H --> I[Maze Updates]
I --> J[Action Logged]
end
```

### Why it Works Nga  
Without Command, directly tied yung movement sa interpretation, so halo-halo yung logic. Every action agad nag-eexecute, so mahirap mag-track ng previous moves and almost impossible mag-add ng undo/redo. Medyo messy and tightly coupled.

With Command, bawat movement is a command object, so standardized siya like MoveUp, MoveLeft, etc. Mas easy mag-add ng bagong actions and may history tracking na, so pwede mag-undo or analyze previous moves. Mas clean separation din between decision-making and execution, so overall mas scalable and maintainable.

### Pseudocode  

```
CLASS Command:
    FUNCTION execute()

CLASS MoveUpCommand IMPLEMENTS Command:
    FUNCTION execute():
        move player upward

CLASS MoveDownCommand IMPLEMENTS Command:
    FUNCTION execute():
        move player downward

CLASS MoveLeftCommand IMPLEMENTS Command:
    FUNCTION execute():
        move player left

CLASS MoveRightCommand IMPLEMENTS Command:
    FUNCTION execute():
        move player right

CLASS PlayerController:
    FUNCTION interpret(emojis):
        meaning = analyze(emojis)

        IF meaning == "UP":
            RETURN MoveUpCommand()
        ELSE IF meaning == "DOWN":
            RETURN MoveDownCommand()
        ELSE IF meaning == "LEFT":
            RETURN MoveLeftCommand()
        ELSE:
            RETURN MoveRightCommand()

CLASS GameEngine:
    FUNCTION processTurn(emojiHints):
        command = PlayerController.interpret(emojiHints)
        command.execute()
```

---

## 3. Structural Pattern  

### Name of Pattern  
**Adapter Pattern**

### Concept in Conyo  
The **Adapter Pattern** is used when different systems or components have different formats but need to work together.

In IskoMatch, this is applied to the **notification system**. There are multiple notification types like match alerts, maze invites, retry notices, and chat unlock notifications, and each one may have different data formats.

Instead of handling each notification separately, the adapter converts all events into one common method like `sendNotification(user, message)`. So kahit iba-iba ang source ng notification, one clean interface lang ang ginagamit, making everything more organized.

### Visual Diagram  

```mermaid
flowchart TD
subgraph Without_Adapter["Without Adapter Pattern"]
A[App] --> B{Notification Type}
B --> C[Match Alert]
B --> D[Maze Invite]
B --> E[Retry Notice]
B --> F[Chat Unlock]
end

subgraph With_Adapter["With Adapter Pattern"]
G[App] --> H[Notification Adapter]
H --> I[Convert Event]
I --> J[sendNotification]
end
```

### Why it Works Nga  
Without Adapter, the app needs to handle every notification type separately, so ang daming if-else logic and methods. Nagiging kalat and repetitive, and mahirap i-extend kapag may bagong notification type.

With Adapter, the app only uses one interface. The adapter na ang bahala mag-convert ng different events into the correct message format. Mas clean, centralized, and mas dali i-maintain. Adding new notification types becomes easier kasi adapter lang ang u-update, hindi buong system.

### Pseudocode  

```
INTERFACE NotificationSender:
    function sendNotification(user, event)

CLASS NotificationEvent:
    property type
    property partnerName

CLASS NotificationAdapter IMPLEMENTS NotificationSender:
    function sendNotification(user, event):

        IF event.type == "MATCH":
            message = "You matched with " + event.partnerName

        ELSE IF event.type == "MAZE_INVITE":
            message = event.partnerName + " invited you to a maze challenge."

        ELSE IF event.type == "MAZE_FAILED":
            message = "Maze failed. You can retry or lose the match."

        ELSE IF event.type == "CHAT_UNLOCKED":
            message = "Chat with " + event.partnerName + " is now unlocked."

        ELSE:
            message = "You have a new notification."

        send message to user
```
