# Ideation, Stress-Testing & Big Design Decisions

Read this only when the user is exploring fresh game ideas, wants a different
or better direction, is unsure between major design/architecture choices, or
wants to stress-test a concept, mechanic, or GDD before building.

These skills are **optional and on-demand**. Never load or suggest them when
the user already has a clear idea and wants to draft the GDD or build.

## Route by intent, not rigid keywords

Listen for what the user is actually trying to solve — not exact phrases:

| User intent / situation | Skill | Source & install (only if missing) |
| :--- | :--- | :--- |
| Stuck on an idea, wants a fresh angle, looking for something different or more original (*"farklı bir şey yapalım", "daha iyi bir fikir var mı?", "bu mekaniği nasıl ilginçleştirebiliriz?"*) | **`bmad-brainstorming`** | `bmad-code-org/bmad-method@bmad-brainstorming` (`npx skills add bmad-code-org/bmad-method@bmad-brainstorming -g`) |
| Has an idea, mechanic, or GDD draft and wants to pressure-test it for weak spots, hidden complexity, or scope creep (*"bu fikir tutar mı?", "eksik veya zayıf yanı ne?", "sıkıştır bakalım"*) | **`grill-me`** | Installed `grill-me` skill (or `/grill-me` slash command) |
| Torn between major **game design, scope, direction, or pivot** choices (*"ne yapalım? A mı B mi?", "2D mi 3D mi?", "turn-based mi real-time mi?", "tercihimden emin değilim"*) | **`llm-council`** | `aiwithremy/claude-skills-llm-council@llm-council` (`npx skills add aiwithremy/claude-skills-llm-council@llm-council -g`) |
| Torn between major **code architecture, system structure, or technical refactor** choices (*"kodu/sistemi nasıl kuralım?", "state machine mi behavior tree mi?", "bu mimari doğru mu?"*) | **`council`** | `warpdotdev/common-skills@council` (`npx skills add warpdotdev/common-skills@council -g`) |

**Quick split (Idea vs. Code):** First ask yourself whether the decision is
about *what the game should be* (design, direction, scope, pivot →
`llm-council`) or *how to build/structure the code* (architecture, technical
tradeoffs, code review → `council`). Never run both for the same question.

## How the conductor runs this phase

1. **Pick one skill for the moment.** Do not stack two ideation or debate
   skills at once — choose the single one that matches the user's current need
   and say why in one sentence.
2. **Check before promising.** Look for the skill in the active session first.
   If it is not installed, name the third-party repository, explain in one
   sentence what it adds, and get explicit confirmation before installing.
   *(Never install silently; third-party skills are not audited or endorsed by
   this project.)*
3. **Give a short brief.** Pass the settled game context (genre, target scope,
   canon, constraints, and relevant `coach-notes.md` preferences) so the skill
   does not start from a blank slate or contradict settled decisions.
4. **Bring back options, not orders.** Summarize the output in plain language
   with one clear recommendation. The user decides what enters the game.
5. **Close the loop into project docs.** Once the user picks a direction,
   record the settled decision in the GDD (and devlog/ADR if relevant) and
   return to the normal coaching loop.
