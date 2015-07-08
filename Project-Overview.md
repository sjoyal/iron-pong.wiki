## Pongers gonna plan

#### User Stories
  * Visitors can see a cohort leaderboard of players to learn about a players wins, losses, win %, and games played
  * Visitors can click on a recent game from a recent games list on the leaderboard page, and view details related to that game
  * Visitors can sort the leaderboard by various metrics so they can analyze rankings further
  * Players can authenticate so that they can submit table tennis game results
  * A player's authentication persists for set amount of time so that additional navigation and results submission can take place
  * **_Stretch_** Players can comment on individual game results so that they can talk trash to other players
  * **_Stretch_** A player can update his/her profile with player information so the profile reflects desired bio details
  * **_Stretch_** Visitors can view a players bio so they can understand the challenges in playing that player
  * **_Stretch_** A visitor can create an additional cohort and the associated players to track the results within Iron Pong
  * **_Stretch_** Users can create a bracket (from selection of # of players) to randomly assign seeding during a tournament

#### Identified Rabbit Holes
  * How do I get a list of players that can play and results tracked (members of a cohort)
  * Calculating player stats for leaderboard
  * Sorting the leaderboard table without entire partial refresh
  * Setting authorization rules so that only members of a cohort can submit results
  * Based on auth_id, users can only submit game results for games they participated in (also _delete / edit_)

#### Release Plan
  * 0.0.0--yak-shaving
  * 0.1.0--scaffolding
  * 0.2.0--leaderboard-results-dummy-data
  * 0.3.0--leaderboard-sort
  * 0.4.0--player-authentication-authorization-persists
  * 0.5.0--submit-results-leaderboard-update
  * **1.0.0--change-the-world**
  * 1.1.0--game-comments
  * 1.2.0--player-profile-page
  * 1.3.0--submit-profile-updates
  * 1.4.0--player-all-games-played
  * **2.0.0--change-the-world-2**
  * 2.1.0--new-cohort
  * 2.2.0--bracket-seeding-generator


