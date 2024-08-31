# Technical Specification: Player Entity for Labyrinth MUD

## Overview

In the Labyrinth MUD, a "Player" represents the active interaction of a User controlling a Character within the game. The Player entity is central to managing in-game actions, storing the state of both the User and their Character, and ensuring a seamless gameplay experience. To optimize the Player entity for MongoDB and align it with the existing architecture, we propose a flattened data structure that merges essential Character properties directly into the Player entity. This approach reduces redundancy and simplifies data retrieval and manipulation while maintaining separate Character entities for long-term persistence and management.

## Objectives

1. **Merge Key Character Data into Player Entity**: Flatten key properties from the Character entity into the Player entity to streamline real-time operations.
2. **Maintain Separate Character Entity**: Retain the Character entity in MongoDB to store long-term character data, enabling persistence and management of multiple characters per user.
3. **Centralize Player Data**: Use the Player entity to track a user’s current character, location, game state, inventory, and other attributes, enabling efficient real-time updates and state management.
4. **Facilitate Role-Based Access Control (RBAC)**: Ensure Player entities support role-based controls for users, distinguishing between Players, Moderators, and Admins.

## Proposed Player Entity Structure

### Required Fields

1. **_id** (ObjectId)
   - The unique identifier for the Player entity in MongoDB.

2. **UserId** (String)
   - A reference to the UserAccount entity that represents the real-world individual.
   - This field serves as a foreign key linking to the UserAccount collection.

3. **CharacterId** (String)
   - A reference to the Character entity that the player is actively controlling.
   - This field serves as a foreign key linking to the Character collection.

4. **Name** (String)
   - The name of the active Character the player is controlling.
   - Pulled directly from the Character entity for immediate access.

5. **CharacterClass** (Enum)
   - The class of the active Character (e.g., Warrior, Mage).
   - Used for gameplay mechanics and abilities.

6. **Race** (Enum)
   - The race of the Character (e.g., Human, Elf).
   - Affects gameplay statistics and interactions.

7. **Level** (Integer)
   - The current level of the Character.
   - Influences game mechanics such as available skills, abilities, and in-game areas.

8. **ExperiencePoints** (Integer)
   - Total experience points accumulated by the Character.
   - Determines level progression.

9. **CurrentRoomId** (String)
   - The ID of the Room the player is currently located in.
   - Links to the Room collection to identify the player's location within the game world.

10. **IsOnline** (Boolean)
    - A flag indicating whether the player is currently online.

### Optional Fields

11. **Inventory** (Array of Objects)
    - An array containing items the player currently possesses.
    - Each item object includes fields such as `ItemId`, `quantity`, and `condition`.

12. **ActiveQuests** (Array of Objects)
    - An array tracking quests that the player is currently engaged in.
    - Each quest object may contain `QuestId`, `currentObjective`, `objectivesCompleted`, and `isComplete`.

13. **Health** (Stat)
    - Represents the player’s current health points, integrating character stats directly into the player entity for immediate access.

14. **Mana** (Stat)
    - Represents the player’s current mana points.

15. **Stamina** (Integer)
    - Represents the player’s current stamina.

16. **Strength, Dexterity, Constitution, Intelligence, Wisdom, Charisma, Luck** (Stat)
    - Various stats pulled from the Character entity and stored for quick access and modifications during gameplay.

17. **StatusEffects** (Array of Objects)
    - An array of status effects currently impacting the player.
    - Each object may contain details like `type`, `duration`, `source`, and `remainingTime`.

18. **Settings** (Object)
    - Stores various settings specific to the player’s experience, such as chat preferences, UI themes, or control configurations.

19. **FriendsList** (Array of Strings)
    - An array of `UserId`s representing friends of the player.
    - Facilitates social interaction within the game.

20. **Warnings** (Array of Strings)
    - An array containing warnings or infractions the player has received from moderators.
    - Used for player behavior tracking and management.

21. **BanStatus** (Boolean)
    - Indicates whether the player is currently banned from the game.
    - Used to manage player access.

22. **LastActive** (Date)
    - Timestamp of the last time the player was active.
    - Useful for tracking player engagement.

### Player Entity Example Document

```json
{
  "_id": "60d5ec49f30d973a4b8b4567",
  "UserId": "60d5ec49f30d973a4b8b1234",
  "CharacterId": "60d5ec49f30d973a4b8b7890",
  "Name": "Arthas",
  "CharacterClass": "Warrior",
  "Race": "Human",
  "Level": 10,
  "ExperiencePoints": 15000,
  "CurrentRoomId": "lobby-room-001",
  "IsOnline": true,
  "Inventory": [
    { "ItemId": "item-001", "quantity": 2, "condition": "good" },
    { "ItemId": "item-002", "quantity": 1, "condition": "poor" }
  ],
  "ActiveQuests": [
    { "QuestId": "quest-123", "currentObjective": "find-the-key", "objectivesCompleted": 2, "isComplete": false }
  ],
  "Health": { "BaseValue": 100, "BuffValue": 0, "DebuffValue": 0 },
  "Mana": { "BaseValue": 50, "BuffValue": 10, "DebuffValue": 0 },
  "Stamina": 75,
  "Strength": { "BaseValue": 20, "BuffValue": 0, "DebuffValue": 0 },
  "Dexterity": { "BaseValue": 15, "BuffValue": 5, "DebuffValue": 0 },
  "Constitution": { "BaseValue": 18, "BuffValue": 2, "DebuffValue": 0 },
  "Intelligence": { "BaseValue": 10, "BuffValue": 0, "DebuffValue": 0 },
  "Wisdom": { "BaseValue": 12, "BuffValue": 0, "DebuffValue": 0 },
  "Charisma": { "BaseValue": 14, "BuffValue": 0, "DebuffValue": 0 },
  "Luck": { "BaseValue": 5, "BuffValue": 0, "DebuffValue": 0 },
  "StatusEffects": [
    { "type": "poison", "duration": 300, "source": "enemy-spider", "remainingTime": 180 }
  ],
  "Settings": { "darkMode": true, "sendOnEnter": false },
  "FriendsList": ["60d5ec49f30d973a4b8b5678", "60d5ec49f30d973a4b8b6789"],
  "Warnings": ["language violation", "spam"],
  "BanStatus": false,
  "LastActive": "2024-08-30T12:34:56Z"
}
```

## **Conclusion**
By flattening key Character attributes into the Player entity, we streamline the real-time gameplay experience and simplify data retrieval and manipulation. This approach allows for efficient state management and enhances gameplay by ensuring that essential player data is readily available. The Player entity serves as a dynamic record that evolves with the player's actions, while the Character entity remains a stable, persistent store of the player's characters and their development over time. This dual-entity structure balances the need for quick access to active player data with the long-term persistence of character development, accommodating both real-time gameplay needs and comprehensive game management.



