# Romance Mechanics Guide

## The 1+2+1 Route Formula

This formula structures romance routes to provide meaningful choice while maintaining narrative coherence.

### Structure Overview
```
1 Failure Route
2 Main Routes (equal weight)
1 True Love Route (high difficulty, high reward)
```

### Failure Route Design

**Purpose**: Create risk. Without possibility of failure, success has no weight.

**Implementation**:
- Clear warning signs before failure point
- Player can recover if they recognize and correct
- Graceful degradation (not sudden cutoff)
- Character reacts authentically to mistreatment

**Common Failure Triggers**:
- Repeatedly choosing options against character's values
- Using romance as manipulation
- Failing to respect boundaries
- Choosing incompatible ideology

**Failure Should Never Be**:
- Arbitrary ("you picked the wrong dialogue 10 hours ago")
- Permanent without warning (always provide chance to recover)
- Punitive (failure should be interesting, not a "game over")

### Main Route Design (The "2")

**Equal Weight Principle**: Both routes must feel valid. Neither should feel like the "wrong" choice or inferior path.

**Route Differentiation**:
- Different relationship dynamics (passionate vs. supportive)
- Different player behaviors required
- Different character growth outcomes
- Equal content quantity and quality

**Example Pairings**:
- Passionate/Rollercoaster vs. Steady/Supportive
- Intellectual Connection vs. Emotional Intimacy
- Equals/Partners vs. Protector/Protected
- Open/Honest vs. Subtle/Unspoken

### True Love Route Design (The Final "1")

**Definition**: The most complex, rewarding route that requires deep understanding of the character.

**Characteristics**:
- Higher difficulty than main routes
- Requires noticing subtle cues throughout story
- Often involves helping character overcome core wound
- Not necessarily the "happiest" ending, but the most narratively satisfying
- May require specific knowledge from companion quest

**Unlock Conditions** (choose appropriate):
- Complete companion quest successfully
- Make specific dialogue choices across multiple events
- Demonstrate understanding of character's secret floor
- Achieve specific gameplay milestones with character
- Pass hidden "understanding check"

**Design Warning**: True Love route should not require guide/walkthrough to achieve. Clues must be present in narrative.

## Event Architecture

### Event Types Detailed

#### Catalyst Events
- **Purpose**: Unlock romance possibility
- **Trigger**: Single dialogue choice OR accumulated interactions
- **Feel**: Organic, not necessarily romantic
- **Example**: Character compliments player's leadership after battle

#### Mandatory Events
- **Purpose**: Ensure core content cannot be missed
- **Placement**: Spread across game (early, mid, late)
- **Content**: Confession, commitment, relationship confirmation
- **Protection**: Trigger regardless of player route through game

#### Optional Events
- **Purpose**: Reward investment and exploration
- **Trigger Conditions**:
  - Character in active party
  - Visiting specific locations
  - Resting at camp with character present
  - Completing side content
- **Content**: Deepening conversations, shared activities, intimate moments
- **Philosophy**: "Walking and companion calls out to talk"

#### Convergence Events
- **Purpose**: Transition from "pursuing" to "together"
- **Timing**: After main arc complete, before endgame
- **Content**: Relationship confirmation, mutual commitment
- **Significance**: Marks shift from tension to partnership

#### Farewell Events
- **Purpose**: Emotional closure before finale
- **Timing**: Late game, after main conflicts resolved
- **Content**: Reflection on journey, reaffirmation of bond
- **Tone**: Bittersweet, acknowledging stakes of final battle

#### Confrontation Events
- **Purpose**: Force exclusivity choice
- **Timing**: Mid-to-late game
- **Trigger**: Multiple active romances reaching threshold
- **Mechanics**: All involved characters demand choice
- **Exceptions**: Some characters accept polyamory (rare, specific)

### Event Pacing Formula

For a standard 40-hour RPG:

```
Hour 0-5:   Catalyst (unlock possibility)
Hour 5-15:  Mandatory Event 1 + 2-3 Optional Events
Hour 15-25: Mandatory Event 2 + 3-4 Optional Events
Hour 25-35: Mandatory Event 3 + Convergence
Hour 35-40: Farewell Event + Confrontation (if needed)
```

Adjust density based on game length and romance focus.

## Confrontation System Design

### Complexity Mathematics

The number of possible confrontation scenarios grows exponentially:

- 2 characters: 3 scenarios (A, B, A+B)
- 3 characters: 7 scenarios
- 4 characters: 15 scenarios
- 5 characters: 31 scenarios

**Practical Limit**: Most games handle up to 3 simultaneous romances. Beyond that, complexity becomes unmanageable.

### Confrontation Design Principles

1. **Character-Specific Reactions**: Each character responds according to personality
   - Jealous types demand immediate choice
   - Secure types give ultimatum with timeline
   - Open-minded types consider polyamory (if designed)

2. **No Invisible Romances**: Characters must acknowledge each other's existence
   - No "dating sim" effect where relationships exist in isolation
   - Characters react to player's behavior with others

3. **Graceful Polyamory**: If supported, must be:
   - Explicitly designed (not default)
   - Character-appropriate (not all characters accept)
   - Complex to achieve (high effort, high reward)

### Sample Confrontation Structure

```
TRIGGER: Player has reached Commitment stage with 2+ characters

EVENT: "The Reckoning"

Phase 1: Individual Confrontations
- Each romance partner approaches player separately
- Presents their feelings and demands
- Player can commit, delay, or hedge

Phase 2: The Gathering (if player hasn't chosen)
- All involved characters confront player simultaneously
- Dialogue must account for all combinations
- Each character speaks according to their personality

Phase 3: The Choice
- Player must select one (or declare polyamory if available)
- Selected: Romance continues
- Rejected: Graceful exit scene
- Polyamory: Only if all parties agree (rare)

CONSEQUENCES:
- Rejected characters become unavailable for romance
- May remain in party but relationship is platonic
- Some characters may leave party (if personality demands)
```

## Multi-Romance Limitations

### Why You Can't Romance Everyone

**Narrative Integrity**: Each romance requires:
- Unique dialogue accounting for relationship state
- Character-specific reactions to story events
- Custom content (scenes, interactions)

**Technical Constraints**:
- Dialogue tree complexity O(n^2) with n romanceable characters
- QA testing must cover all combinations
- Voice acting costs scale with content

**Practical Limits**:
- Maximum 4-6 fully realized romance options
- Maximum 3 simultaneous active romances
- Polyamory limited to 1-2 specific character combinations

### Managing Player Expectations

- Clearly signal which characters are romanceable early
- Provide explicit "not interested" dialogue for non-romanceable
- If character seems romanceable but isn't, explain why in narrative
- Never tease romance that isn't deliverable

## Event Design Templates

### Mandatory Event Template

```markdown
# Mandatory Event: [Name]

## Trigger
- Condition: [What activates this event]
- Priority: [High - cannot be skipped]

## Scene
### Setup
[2-3 sentences establishing context]

### Conflict
[What creates tension in scene]

### Player Choice Point
**Option A**: [Dialogue choice]
- Result: [Immediate consequence]
- Route Influence: [Pushes toward which route]

**Option B**: [Dialogue choice]
- Result: [Immediate consequence]
- Route Influence: [Pushes toward which route]

**Option C**: [Dialogue choice - if failure possible]
- Result: [Immediate consequence]
- Warning: [Clear signal this is risky]

### Resolution
[How scene concludes regardless of choice]

## Character Development
- Surface Trait Demonstrated: [Which known trait appears]
- Secret Floor Revealed: [What new depth emerges]
- Relationship Progression: [How romance advances]

## Technical Notes
- Variables Set: [What flags change]
- Prerequisites: [What must be true before trigger]
- Blocking Conditions: [What prevents trigger]
```

### Optional Event Template

```markdown
# Optional Event: [Name]

## Trigger
- Condition: [Specific requirement]
- Probability: [If random, chance percentage]

## Scene
### Discovery
[How player finds this content]

### Interaction
[What happens when triggered]

### Choice (if applicable)
**Option A**: [Rewarding choice]
**Option B**: [Alternative rewarding choice]

## Reward
- Content: [What player gains]
- Relationship: [How bond deepens]
- Replay Value: [Why players seek this on repeat playthroughs]

## Technical Notes
- Party Requirements: [Who must be present]
- Location Requirements: [Where it triggers]
- Exhaustibility: [Can it happen multiple times?]
```
