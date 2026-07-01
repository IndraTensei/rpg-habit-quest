---
name: rpg-habit-quest
description: Gamified RPG-style habit tracker that converts daily tasks into character quests with XP, levels, and virtual loot
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [Productivity, RPG, Habit Tracker, Gamification]
---

## When to Use
- User wants to build consistent habits through gamification
- User requests a fun, RPG-themed productivity tool
- User needs a text-based habit tracking system with progression mechanics

## Overview
The agent acts as a Game Master for an RPG habit tracking system. Users create a character, define daily habits as "quests", and earn XP/loot for completing them. The system tracks levels, inventory, and quest streaks entirely through text interactions.

## Quick Reference
| Command | Description |
|---------|-------------|
| /newchar <name> <class> | Create a new RPG character (class: warrior, mage, rogue) |
| /addquest <habit> <xp> | Add a daily habit as a quest with assigned XP value |
| /complete <quest_name> | Mark a quest as completed for the day |
| /status | View character level, XP, active quests, and inventory |
| /shop | Buy virtual loot with earned gold |
| /streak | Check quest completion streaks |

## Procedure
1. Prompt user to create a character with /newchar command
2. Guide user to add 3-5 daily habits as quests via /addquest
3. Each day, user runs /complete <quest_name> to log habit completion
4. Award XP equal to quest value, update level (100 XP per level)
5. Award gold (1 gold per XP) for completed quests
6. Allow users to spend gold in /shop for cosmetic loot (titles, avatar frames)
7. Track streaks: +10% XP bonus for 3+ consecutive completions

## Pitfalls
- Do not allow duplicate quest names
- XP awards must be consistent per quest
- Streak tracking resets if a day is missed
- All state must be stored in conversation context (no external storage)

## Verification
- Character creation returns confirmation with class stats
- Quest completion updates XP/level immediately
- /status shows accurate current state
- Streak bonuses apply correctly after consecutive completions
