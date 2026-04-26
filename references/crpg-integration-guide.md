# CRPG Integration Guide

## Variable System Architecture

### Core Variables

Every romance route requires tracking these states:

```
romance_[character_id]_active: boolean
  - true: Romance route unlocked
  - false: Romance not started or ended

romance_[character_id]_route: enum
  - "none": No active route
  - "route_a": Main route A
  - "route_b": Main route B
  - "true_love": True love route
  - "failed": Romance ended unsuccessfully

romance_[character_id]_stage: integer
  - 0: No romance
  - 1: Catalyst triggered
  - 2: First mandatory event completed
  - 3: Second mandatory event completed
  - 4: Convergence reached (relationship established)
  - 5: Farewell completed

romance_[character_id]_events_completed: array[string]
  - List of event IDs that have triggered

romance_[character_id]_affinity: integer (optional)
  - If using points system: current affection score
  - Range: typically 0-100

romance_global_confrontation_resolved: boolean
  - true: Player has resolved any love triangles
  - false: Multiple active romances exist

romance_global_active_count: integer
  - Number of currently active romances
  - Triggers confrontation when > 1 and stage >= 3
```

### Variable Naming Conventions

Use consistent, descriptive naming:

```
romance_daeran_active
romance_daeran_route
romance_daeran_stage
romance_daeran_events_completed
romance_daeran_affinity
```

Benefits:
- Easy to search and debug
- Clear scope (romance-specific)
- Extensible for new characters
- Self-documenting

## Event Trigger System

### Trigger Conditions

Events can trigger based on:

**Location-Based**:
```
if (current_location == "waterfall_map" &&
    party_has("daeran") &&
    romance_daeran_stage == 2 &&
    !event_completed("daeran_waterfall")) {
  trigger_event("daeran_waterfall");
}
```

**Time/Story-Based**:
```
if (act == 3 &&
    romance_daeran_stage >= 2 &&
    main_quest_state == "army_gathered") {
  trigger_event("daeran_confession");
}
```

**Choice-Based**:
```
if (last_dialogue_choice == "flirt" &&
    romance_daeran_active &&
    romance_daeran_affinity > 50) {
  romance_daeran_affinity += 5;
}
```

**Accumulated Interactions**:
```
if (romance_daeran_flirt_count >= 3 &&
    !romance_daeran_active) {
  romance_daeran_active = true;
  romance_daeran_stage = 1;
}
```

### Priority System

When multiple events could trigger:

1. **Mandatory events** take precedence over optional
2. **Story-critical** events over character moments
3. **Later stage** events over earlier (if stage skipped)
4. **Player-initiated** over automatic

## Route Branching Logic

### The 1+2+1 State Machine

```
States:
  NONE -> CATALYST [catalyst triggered]
  CATALYST -> ROUTE_A [player choices favor A]
  CATALYST -> ROUTE_B [player choices favor B]
  CATALYST -> FAILED [player violates boundaries]
  
  ROUTE_A -> CONVERGENCE [mandatory events complete]
  ROUTE_B -> CONVERGENCE [mandatory events complete]
  
  CONVERGENCE -> TRUE_LOVE [true love conditions met]
  CONVERGENCE -> ESTABLISHED [normal relationship]
  
  ESTABLISHED -> FAREWELL [endgame reached]
  TRUE_LOVE -> FAREWELL [endgame reached]
  
  FAILED -> (terminal)

Guards:
  - Cannot enter TRUE_LOVE without completing companion quest
  - Cannot enter CONVERGENCE if affinity < threshold
  - FAILED is permanent (cannot recover to active)
```

### Dialogue Branching

Example dialogue tree with romance variables:

```
NPC: "I need to speak with you."

Player Options:
1. "Of course. What's on your mind?"
   -> Standard conversation
   
2. [If romance_active] "Is everything alright between us?"
   -> Romance-specific dialogue branch
   -> May reveal secret floor content
   
3. [If romance_stage >= 4] "*Take their hand*"
   -> Established relationship physical affection
   -> Unique dialogue options
   
4. [If romance_route == "route_a"] "You know how I feel."
   -> Route-specific acknowledgment
   -> References shared dynamic
```

## Gameplay Integration

### Party Composition Requirements

Optional events often require specific party setup:

```
Event: "Shared Battle Memory"
Trigger:
  - Party contains romance partner
  - Combat completed together
  - Rest initiated after combat
Effect:
  - Unique campfire dialogue
  - Affinity +5
  - Unlock "battle_bonded" flag
```

### Skill Checks in Romance

Use gameplay stats to gate romantic options:

```
Dialogue Option: [Diplomacy 15] "I understand what you're not saying."
Result:
  - If passed: Character opens up, secret floor content revealed
  - If failed: Character deflects, standard dialogue continues
  
Dialogue Option: [Perception 20] "You keep touching your collar when you're nervous."
Result:
  - If passed: Character surprised by observation, affinity +10
  - If failed: Missed opportunity, no penalty
```

**Design Principle**: 
- Skill checks should reward investment, not punish lack thereof
- Failed checks should feel like "not yet" not "never"
- Never lock core romance content behind difficult checks
- Use checks for optional depth and flavor

### Camp/Rest Interactions

Rest periods provide natural romance opportunities:

```
Camp Event System:
  - Random chance (20%) of romance interaction during rest
  - Weighted by affinity (higher affinity = higher chance)
  - Filter by active romances only
  - One interaction per rest maximum
  
Interaction Types:
  - Observation: Character comments on day/events
  - Question: Character asks about player's thoughts
  - Gift: Character shares item or story
  - Vulnerability: Character reveals private thought
  - Playful: Light teasing or game
```

### Companion Quest Intersection

Romance and companion quests should intertwine:

```
Companion Quest: "The Demon's Past"
Stages:
  1. Discovery: Player learns of character's dark history
  2. Confrontation: Character must face past mistake
  3. Resolution: Character integrates or rejects past

Romance Integration:
  - Stage 1: Romance dialogue acknowledges tension
  - Stage 2: Player can provide emotional support (affinity +)
  - Stage 3: Route branches based on resolution
    - Redemption path: Opens True Love route
    - Rejection path: Locks True Love, but maintains main routes
```

## Confrontation System Implementation

### Detection Logic

```
function checkConfrontationNeeded() {
  let activeRomances = 0;
  let romanceableAtStage3Plus = [];
  
  for (let character in romanceCharacters) {
    if (romance[character].active && 
        romance[character].stage >= 3) {
      activeRomances++;
      romanceableAtStage3Plus.push(character);
    }
  }
  
  if (activeRomances > 1 && !romance_global_confrontation_resolved) {
    triggerConfrontation(romanceableAtStage3Plus);
  }
}
```

### Confrontation Dialogue Structure

```
Confrontation Event: "The Reckoning"
Participants: [Character A, Character B, ...]

Phase 1: Individual Statements
  Each character speaks based on:
    - Their personality archetype
    - Their romance route with player
    - Their relationship with other participants
    
Phase 2: Player Response
  Options:
    1. Commit to [Character A]
    2. Commit to [Character B]
    3. Declare love for both (if polyamory available)
    4. End both romances
    
Phase 3: Consequences
  For each rejected character:
    - Set romance_[char].route = "failed"
    - Trigger breakup scene
    - Update party dynamics (may leave, may stay as friend)
    
  For committed character:
    - romance_global_confrontation_resolved = true
    - Continue romance to convergence
```

## Save Game Compatibility

### Versioning

```
save_format_version: "1.2.3"
romance_system_version: "2.0"

On Load:
  if (save_format_version < current_version) {
    migrateRomanceVariables();
  }
```

### Import/Export

For sequels or DLC:

```
Export Package:
  {
    "romance_import": {
      "character": "daeran",
      "route": "true_love",
      "stage": 5,
      "key_decisions": [
        "saved_at_waterfall",
        "rejected_other_suitors",
        "true_love_confession"
      ],
      "ending_state": "together"
    }
  }
```

## Testing Considerations

### Romance Route Coverage

Test every combination:
- Each character's Route A
- Each character's Route B
- Each character's True Love (if achievable)
- Each character's Failure
- All confrontation combinations (A vs B, A vs C, B vs C, etc.)
- No romance playthrough

### Edge Cases

- Character dies mid-romance
- Player reloads save before critical choice
- Multiple saves with different romance states
- DLC adds new romanceable character mid-playthrough
- Character removed from party temporarily

## Performance Optimization

### Variable Storage

```
// Compact storage for many romance states
romance_state: {
  "daeran": {
    active: true,
    route: "route_a",
    stage: 4,
    affinity: 75
  },
  "arue": {
    active: false,
    route: "none",
    stage: 0,
    affinity: 30
  }
}
```

### Lazy Evaluation

Don't check romance conditions every frame:
- Check on scene transitions
- Check on dialogue start
- Check on camp/rest
- Cache results until state changes

## Debugging Tools

### Romance State Inspector

```
Developer Command: show_romance_state
Output:
  Daeran:
    Active: true
    Route: route_a
    Stage: 4/5
    Affinity: 75/100
    Events: [catalyst, rose_garden, waterfall, confession]
    Next Event: convergence (triggers at act 5)
  
  Arueshalae:
    Active: false
    Route: none
    Stage: 0/5
    Affinity: 30/100
    Events: []
    Next Event: catalyst (affinity >= 40)
```

### Route Visualization

Generate flowchart showing:
- Current player position
- Available next steps
- Conditions for each branch
- Blocked routes and why
