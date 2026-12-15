# CarcaGem Review :  From Product Definition to AI Collaboration

## **In one sentence:** AI Coding lowers the cost of turning an idea into a prototype; making that prototype understandable, easy to use, and trustworthy still requires sound product judgment, verifiable constraints, and continuous iteration.

>

### 01 | Clear rules do not automatically make a clear product

**Project example:** A CarcaGem turn includes drawing and rotating a tile, choosing where to place it, deciding whether to deploy an explorer, and resolving feature completion and scoring. At each step, players need to know what they can do, why an action is valid, and what will happen next. The Next Tile panel, legal placement cues, undo, remaining-tile view, and Action History therefore need to support the decision the player is making in that moment.

**What I learned:** A PRD cannot stop at a list of rules. It should describe user journeys, interface feedback, cancellation paths, and exceptional states. Interaction design directly affects whether players can get into the game smoothly; the same rules can produce very different experiences depending on how the interface organizes them.

|   |   |
| - | - |

### 02 | Desktop and mobile are different contexts, not one page at different sizes

**Project example:** On desktop, players can hover to preview legal placements, move information panels, and view player details alongside the action log. Mobile has no hover, so those cues need a tap-based equivalent. It also requires deliberate choices for touch targets, pinch-to-zoom, portrait panel placement, and safe areas.

**What I learned:** I treat PC and mobile as two experiences that need separate acceptance checks, rather than checking only whether the layout is responsive. For each, I map the key tasks, input methods, information density, and layout priorities, then verify that players can complete the full flow on that device.

|   |   |
| - | - |

### 03 | Turn aesthetic judgment into criteria people can compare

**Project example:** The tile art evolved through several visual directions before narrowing to the Underwater and Twilight watercolor themes. Review required comparing beach and sea readability, clarity and detail along the foam boundary, color harmony across joined tiles, icon legibility at small sizes, and the visual hierarchy between controls and the board.

**What I learned:** “Looks good” is not enough as a decision. I first define observable criteria, then study how established tabletop games handle setup, information panels, and interaction feedback to identify principles that fit CarcaGem. This makes aesthetic choices easier to discuss, review, and turn into concrete revisions.

|   |   |
| - | - |

### 04 | Define acceptance criteria before deciding which details deserve polish

**Project example:** Whether a boardwalk aligns correctly at a tile edge, whether the beach–sea boundary stays in place, and whether scoring is correct can affect the rules or the winner, so they take priority. A subtle highlight variation in one image can be scheduled for later visual refinement according to its user impact and cost.

**What I learned:** A product manager has to balance user impact, repair cost, and release timing. Low-impact details should not consume disproportionate iteration time, but a defect that causes confusion, misplays, or doubts about fairness cannot be waved through to meet a deadline. I make acceptance criteria and priorities explicit before implementation.

|   |   |
| - | - |

### 05 | A strong prompt is an executable acceptance brief

**Project example:** For a tile redesign, I specify the source directory and tile numbers, then state that the beach, sea, and boardwalk outlines, proportions, and relative positions must remain fixed. I separately describe the textures and palette that may change, elements that must not be added, output dimensions, and requirements such as centering a boardwalk at an edge exit.

**What I learned:** I structure prompts around reference material, fixed constraints, allowed changes, prohibited changes, output specifications, and acceptance checks. This reduces guesswork and lets me review the result point by point. The same method works for code: defining the goal, boundaries, and completion conditions is more useful than piling on adjectives.

|   |   |
| - | - |

### 06 | Batch related feedback into one review cycle

**Project example:** A complete walkthrough often surfaces layout, copy, state feedback, and asset consistency issues at the same time. I finish the relevant user journey first, group findings by page or feature, assign priorities, and give related items shared acceptance criteria instead of starting a new change cycle for every small observation.

**What I learned:** This reduces repeated communication and context switching, and gives AI a clearer view of the full scenario. Batching still requires clear boundaries: I group related changes together without mixing unrelated requests, so the result remains reviewable and regression risks are easier to spot.

|   |   |
| - | - |

### 07 | Build small tools for product definition and debugging

**Project example:** The project uses a local tile-composition tool to drag, rotate, and arrange tiles, making it quick to inspect combinations. Supporting views help examine positions and states when reproducing board issues. A visual tool turns “this placement looks wrong” into a concrete layout that can be checked repeatedly.

**What I learned:** Tool-building is part of product development, not a side task. A lightweight HTML tool can reduce repeated screenshots, verbal descriptions, and manual trial and error. In AI Coding work, I look for frequent, error-prone steps and build small tools to improve definition, verification, and debugging.

|   |   |
| - | - |

### 08 | Turn effective ways of working into reusable skills

**Project example:** Over time, rule analysis, asset inventory, concept selection, cross-device interaction checks, online-state verification, and release checks became a repeatable workflow. I captured those practices in a reusable board-game design and development skill so future tasks could follow the same steps and checkpoints.

**What I learned:** What an AI project can preserve is more than code: it can include prompt structures, acceptance templates, asset conventions, and decision processes. Writing effective practices down as reusable skills shortens the start of the next task and reduces reliance on personal memory for quality.

|   |   |
| - | - |

### 09 | Use AI matches for balance analysis and regression checks

**Project example:** CarcaGem supports AI players and includes scripts for AI match benchmarking and strength evaluation. With fixed random seeds and explicit strategy settings, repeated runs can compare wins, score margins, turn counts, and decision time. The same scenarios can also reveal whether a strategy change causes a clear regression.

**What I learned:** AI can serve as a repeatable test subject as well as an opponent. To compare victory thresholds or strategy parameters, I define the metrics and experimental conditions before running simulations; I do not present data as validated if the runs have not actually been performed. This moves game-balance discussions from intuition toward testable hypotheses.

|   |   |
| - | - |

### 10 | Let generative AI and traditional design tools do what each does best

**Project example:** Image models are good at watercolor texture and rich detail, but may not obey every tile boundary precisely. I use Illustrator to define region outlines and element positions, then ask the model to add texture within those constraints. I still check how the tiles join and use real-player feedback to catch issues that are hard to see in a static image.

**What I learned:** I treat generative AI as a creative accelerator, not a replacement for geometric precision or user judgment. Defining structure first, generating detail second, and validating through tile joins and playtesting brings creativity, precision, and usability into one iteration loop. Version control matters too: it makes each change traceable, comparable, and reversible.

## Building CarcaGem has reinforced that the core value of AI Coding is not to make product managers think less, but to move their thinking into runnable, verifiable prototypes sooner. Product Manager‘s role is to turn ambiguous goals into rules, interactions, visual standards, and quality criteria, then keep correcting the product through user feedback, automated tests, and continuous iteration.

