---
name: owlcat-romance-designer
description: >
  A comprehensive skill for designing structured romance arcs in CRPGs (Computer Role-Playing Games)
  and narrative-driven games. Use this skill whenever the user wants to create romantic storylines,
  design companion romance routes, write relationship mechanics, develop character interactions,
  or structure romantic narratives with branching paths. This applies to game writing, visual novel
  design, interactive fiction, or any narrative system requiring systematic romance design. The skill
  provides structured frameworks for character design, romance mechanics, writing techniques, and
  CRPG system integration based on Owlcat Games' proven methodologies.
---

# Owlcat Romance Designer

## Overview

This skill provides a systematic, structured approach to designing romantic storylines in CRPGs and narrative-driven games. Based on proven methodologies from Owlcat Games (Pathfinder: Kingmaker, Pathfinder: Wrath of the Righteous, Warhammer 40K: Rogue Trader), it ensures comprehensive, scalable romance design that balances artistic vision with technical implementation.

The methodology covers four core pillars:
- **Character Design**: Building compelling romance candidates with depth and authenticity
- **Romance Mechanics**: Structuring romance arcs with proper pacing, events, and branching
- **Writing Techniques**: Crafting emotionally resonant romantic content without awkwardness
- **CRPG Integration**: Embedding romance systems within game mechanics and narrative frameworks

## When to Use This Skill

Activate this skill when users request:
- Romance route design or companion relationship arcs
- Character development for romanceable NPCs
- Romantic scene writing or dialogue design
- Romance system mechanics (affinity, triggers, events)
- Multi-romance or polyamory scenario design
- Narrative branching for romantic storylines
- Integration of romance with gameplay systems
- Analysis or critique of existing romance designs

## Workflow

### Phase 1: Character Foundation (REQUIRED first step)

Before designing any romance, establish the character foundation:

1. **Character Roster Analysis**
   - Identify all potential companions/romance candidates
   - Map alignment/personality distribution (ensure balance)
   - Define gameplay role and party utility
   - Note cultural/background diversity requirements
   - Assign romance archetype tags (e.g., "shy outsider", "charming rogue", "tormented soul")

2. **Core Character Profile**
   For each romance candidate, document:
   ```
   CHARACTER PROFILE TEMPLATE
   ==========================
   Name: [Character Name]
   Archetype: [Romance archetype tag]
   Alignment: [Moral/ethical stance]
   Background: [2-3 sentence origin summary]
   Party Role: [Gameplay function]
   
   Surface Layer (Known to All):
   - Public personality traits
   - Observable behaviors
   - Social mask/presentation
   
   Secret Floor (Romance-Only Depth):
   - Hidden vulnerabilities
   - Private fears/desires
   - Emotional immaturity areas
   - Past trauma affecting relationships
   - Growth arc potential
   
   Romance Viability: [Why this character works as romance option]
   Non-Negotiable Traits: [Core characteristics that cannot change]
   ```

3. **Relationship Matrix**
   Create a grid showing:
   - Which characters can romance each other
   - Compatibility conflicts (love triangles, rivalries)
   - Polyamory possibilities and constraints
   - Exclusivity requirements per character

### Phase 2: Romance Arc Architecture

Design the structural framework using the **1+2+1 Formula**:

#### The Formula
- **1 Failure Route**: How the romance can fail through player actions
- **2 Main Routes**: Two equally valid relationship dynamics
- **1 True Love Route**: Deep, challenging route requiring full understanding

#### Event Structure

**Catalyst (Trigger Event)**
- The moment romance possibility unlocks
- NOT necessarily flirtatious
- Can be triggered by: specific dialogue choice, player action admiration, accumulated interactions
- Must feel organic to character personality

**Event Types**

| Type | Purpose | Frequency | Example |
|------|---------|-----------|---------|
| Mandatory | Ensure romance cannot be accidentally missed | 3-5 per route | Confession scene, commitment moment |
| Optional | Reward exploration and investment | 5-10 per route | Waterfall bathing scene, shared combat moment |
| Convergence | Mark transition from active arc to established relationship | 1 | "We are together now" confirmation |
| Farewell | Emotional closure as game nears end | 1-2 | Final camp conversation before finale |
| Confrontation | Force choice when multiple romances active | 1-2 | Love triangle resolution |

#### Event Design Template
```
EVENT DESIGN TEMPLATE
=====================
Event Name: [Descriptive title]
Type: [Mandatory/Optional/Convergence/Farewell/Confrontation]
Trigger Condition: [Specific requirement to activate]
Location: [Where it occurs]
Party Requirements: [Who must be present]

Scene Summary:
[3-5 sentence description of what happens]

Player Choices:
1. [Choice A] -> Leads to [Outcome/Route]
2. [Choice B] -> Leads to [Outcome/Route]
3. [Choice C] -> Leads to [Failure/Alternative]

Emotional Beat: [What feeling this scene should evoke]
Character Revelation: [What new depth is revealed]
Romantic Progression: [How relationship advances]
```

### Phase 3: Route Design

For each romance route, define the relationship dynamics:

**Route A: [Dynamic Name]**
- Core premise: [One-sentence description]
- Player behavior required: [How to achieve this route]
- Character growth: [How companion evolves]
- Key scenes: [List of pivotal moments]
- Ending type: [Resolution flavor]

**Route B: [Dynamic Name]**
- Core premise: [One-sentence description]
- Player behavior required: [How to achieve this route]
- Character growth: [How companion evolves]
- Key scenes: [List of pivotal moments]
- Ending type: [Resolution flavor]

**True Love Route: [Name]**
- Unlock condition: [Specific requirements]
- Core challenge: [What makes this difficult]
- Player understanding required: [What they must realize about character]
- Unique scenes: [Exclusive content]
- Ending significance: [Why this matters narratively]

**Failure Route: [Name]**
- Trigger conditions: [What causes failure]
- Graceful exit: [How to end without player frustration]
- Character reaction: [Authentic response to rejection/mistreatment]
- Consequences: [Gameplay/narrative impact]

### Phase 4: Writing and Sensory Design

Apply Owlcat's writing methodology for romantic content:

**Authenticity Principles**
- Embrace vulnerability: Romance touches soft, unguarded places
- Accept awkwardness: Genuine emotion is slightly uncomfortable
- Target specific audiences: Not every romance appeals to everyone (this is good)
- Avoid "universal ideal" characters: Specificity creates stronger connection

**Sensory Detail Techniques**
- Use tactile imagery: "warm and dry hands" creates stronger memory than visual description alone
- Invoke smell/taste: These senses connect directly to memory centers
- Employ strategic implication: Use "fireplace cuts" - imply intimacy rather than showing explicitly
- Detail close-ups: Focus on small, meaningful gestures (lighting a cigarette from another's)
- Environmental atmosphere: Weather, lighting, temperature as emotional mirrors

**Dialogue Design**
- Give characters verbal tics that reveal background (e.g., demon character misusing idioms)
- Create "secret language" between couple
- Ensure dialogue options reflect relationship stage
- Maintain character voice consistency even in intimacy

### Phase 5: CRPG Integration

Embed romance within game systems:

**Variable Management**
- Romance active flag: Boolean per romanceable character
- Affection counter: Numeric (if using points system)
- Route tracker: Current dynamic (Route A/B/True Love/Failure)
- Event flags: Which scenes have triggered
- Confrontation state: Whether love triangle resolved

**Gameplay Integration**
- Party composition requirements for optional events
- Combat scenarios as romantic bonding moments
- Skill checks for romance-relevant dialogue options
- Camp/rest interactions as relationship development spaces
- Companion quests intersecting with romance arcs

**Branch Complexity Management**
- Document variable dependencies
- Track route exclusivity rules
- Plan for save-import scenarios (if sequel possible)
- Account for character death/removal contingencies

## Output Templates

### Master Romance Design Document

```markdown
# Romance Design Document: [Game Title]

## Character Roster
[Table of all companions with romance viability]

## Romance Matrix
[Grid showing possible pairings and conflicts]

## [Character Name] Romance Route

### Character Profile
[Completed profile template]

### Route Overview
- Route A: [Name] - [Description]
- Route B: [Name] - [Description]
- True Love: [Name] - [Description]
- Failure: [Name] - [Description]

### Event Chain
1. [Catalyst Event]
2. [Mandatory Event 1]
3. [Optional Event 1]
4. [Mandatory Event 2]
5. [Optional Event 2]
6. [Convergence Event]
7. [Farewell Event]

### Variable Requirements
- romance_active_[character]: boolean
- route_[character]: enum [A, B, true_love, failed]
- events_completed: array

### Writing Guidelines
- Tone: [Emotional register]
- Key sensory motifs: [Recurring imagery]
- Dialogue style: [Speaking patterns]
- Intimacy approach: [Explicit vs. implied]

### Integration Notes
- Companion quest intersections: [List]
- Party composition requirements: [List]
- Skill/stat requirements: [List]
- Confrontation triggers: [Conditions]
```

### Scene Writing Brief

```markdown
# Scene Brief: [Scene Name]

## Context
- Relationship stage: [Early/Middle/Late/Convergence]
- Previous event: [What led here]
- Current route: [A/B/True Love]

## Setting
- Location: [Specific place]
- Atmosphere: [Mood/environmental details]
- Time: [Day/night/season significance]

## Characters Present
- [Character 1]: [Emotional state]
- [Character 2]: [Emotional state]

## Scene Goals
1. [Narrative objective]
2. [Emotional objective]
3. [Character revelation objective]

## Key Beats
1. [Setup - 2-3 sentences]
2. [Rising tension - 2-3 sentences]
3. [Crisis moment - Player choice point]
4. [Resolution - Branch A]
5. [Resolution - Branch B]

## Writing Notes
- Sensory focus: [Which senses to emphasize]
- Dialogue tone: [Style guidance]
- Implication level: [What to show vs. suggest]
- Emotional target: [How player should feel]
```

## Reference Files

For detailed guidance on specific aspects, consult:

- `references/character-design-guide.md` - Deep dive into secret floor methodology, archetype design, and character balancing
- `references/romance-mechanics-guide.md` - Detailed event structure, route formulas, and confrontation design
- `references/writing-techniques-guide.md` - Sensory writing, dialogue craft, implication techniques, and authenticity
- `references/crpg-integration-guide.md` - Variable systems, gameplay integration, and technical implementation

## Quality Checklist

Before finalizing any romance design, verify:

- [ ] Character has compelling surface personality (would be interesting without romance)
- [ ] Secret floor reveals authentic vulnerability (not just "darker version" of surface)
- [ ] Romance feels organic to character (not bolted-on)
- [ ] 1+2+1 formula provides meaningful choice diversity
- [ ] Failure route is fair (clear warnings, not arbitrary punishment)
- [ ] True love route requires genuine understanding (not just completionism)
- [ ] Mandatory events prevent accidental misses
- [ ] Optional events reward investment without gating core content
- [ ] Confrontation system handles multi-romance gracefully
- [ ] Sensory details create memorable moments
- [ ] Writing embraces vulnerability without cringe
- [ ] Technical variables support all branches cleanly

## Example: Mini-Route Design

**Character**: A withdrawn scholar who speaks in riddles
**Archetype**: "Tortured intellectual"
**Secret Floor**: Fear of being truly known; hides behind complexity because simplicity feels naked

**Route A (Mental Dance)**: Romance conducted through intellectual sparring, never explicitly acknowledged but deeply felt. Both parties pretend it's just philosophical debate.

**Route B (Gentle Unraveling)**: Patiently creating safe space where scholar can drop the riddles. Acknowledges vulnerability directly.

**True Love (The Naked Truth)**: Scholar voluntarily speaks plain truth for first time, not because forced but because they want to be known. Requires player to notice when riddles are deflection vs. genuine expression.

**Failure (Fortress)**: Player treats riddles as game to solve rather than shield to respect. Scholar retreats permanently.

**Key Event**: Optional scene where scholar misquotes a poem they claim to love. If player notices and asks about it, reveals they never actually read it - just thought it sounded impressive. Moment of accidental honesty.
