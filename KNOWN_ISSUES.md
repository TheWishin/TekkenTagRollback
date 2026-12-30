# Tekken Tag Rollback · Known issues in 0.1.0-beta.1

Try a short offline fight before your first [online match](ONLINE.md). Keep the ISO in place after building. Close the game and back up the `save` folder before replacing the beta.

## Online matches

- **Expect input delay.** This beta uses lockstep. Each PC waits for both players’ inputs, so a late packet can pause the fight. Rollback is still in development. Start with **Settings** → **Online input delay** → **Auto**.
- **Two PCs can disagree.** Identical results across all x64 processors and internet connections are still unproven. Compare the game version and build ID before playing. Stop if the screens diverge, a desync ends the match or the winners differ.
- **Some lobby features may be missing.** A working lobby is required. Ranked play, tournaments and spectator controls depend on what the server enables. A relay may be unavailable if a direct connection fails.
- **Online fights skip the normal setup.** Wait for the round to start before pressing buttons. Loading can take up to half a minute; keep the window open. Start and Select cannot pause the fight. Closing the game during a match counts as leaving. Online sessions use a separate memory card.

## Tekken Tag Tournament

- Two people play online. Each controls both fighters on one team. Four separate players cannot join a single fight.
- Unknown cannot be picked online. Panda, Alex, Tetsujin, Tiger Jackson and Angel have their own tile, but share a place in the game with Kuma, Roger, Mokujin, Eddy and Devil. Those two cannot form a team. Team order, costumes and stages still need testing in different combinations. Check the opening fighter and tag in your partner. If either looks wrong, record all four picks in order and what appeared.
- A working VS match says little about the rest of the disc. Complete offline playthroughs, unlocks and movies remain unverified.
- There is no verified minimum PC for smooth fights. If the game runs slowly offline, try **Settings** → **Internal resolution** → **Native**.
- **16:9** stretches the 4:3 picture. This beta has no real widescreen view yet.

## If a match goes wrong

Before playing again, both players should use **Report a problem...** on the **Play offline** tab. Note the build IDs, processors, teams, stage, round and whether the problem followed a tag or rematch. Check the report for private information before sharing. Keep your ISO, game files, memory dumps and saves private. See [Troubleshooting](TROUBLESHOOTING.md) for specific messages.
