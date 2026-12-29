# Pickup

**2026-12-29.** A bare plugin that builds and does nothing yet; never started in a client. Public: github.com/fevra-dev/Vigor.
The first CI run failed only because the secret scan had no earlier commit to compare with. The next pull request is the first real test of CI.

- **Decided by the operator:** the name, its own plugin (not part of Foe or First Peasant View), and these looks as options: *Vials, Numerals, Alcove, Eyelids,
  Orbs, Carved orbs, Enso, Horizon, Bars*, plus *Diablo*. The mockup is in First Peasant View, branch `feat/eye-view-home`:
  `docs/mockups/2026-12-29-hud/index.html`.
- **Answered:** the game's run and prayer orbs can be moved. Read `docs/research/2026-12-29-moving-orbs.md`.
- **Test for the operator, not urgent (needed before the second version):** in resizable mode, install *All-in-One Orbs* from the Plugin Hub, turn off
  *Move orbs as a group*, and Alt-drag the prayer and run orbs to the bottom middle. Do both work when clicked in the normal view, in First Peasant
  View's eye view, and while leaning out? Result: not tried yet.
- **Decided by the operator (2026-12-29):** the first version only draws. Moving the game's orbs, so the looks can be clicked, comes second.
- **Next:** `superpowers:brainstorming` for the first version, then a spec, a grill and a plan. No code before that. Moving the orbs gets its own ADR later.
