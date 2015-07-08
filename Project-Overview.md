## Pongers gonna plan

### User Stories

#### MVP
  * Visitors can see a cohort leaderboard of players to see who has the most wins [#17](https://github.com/sjoyal/iron-pong/issues/17)
  * Visitors can see a list of the results for the most recent 10 games played [#18](https://github.com/sjoyal/iron-pong/issues/18)
  * Visitors can click on a recent game from the recent games list and view details related to that game [#19](https://github.com/sjoyal/iron-pong/issues/19)
  * Visitors can see a cohort leaderboard of players to see who has the most losses [#20](https://github.com/sjoyal/iron-pong/issues/20)
  * Visitors can see a cohort leaderboard of players to see who has the highest win percentage [#20](https://github.com/sjoyal/iron-pong/issues/20)
  * Visitors can see a cohort leaderboard of players to see who has played the most games [#20](https://github.com/sjoyal/iron-pong/issues/20)
  * Players can see the game results submission page [#22](https://github.com/sjoyal/iron-pong/issues/22)
  * Players can select players, enter score, enter winner, and enter game summary on the game results submission page [#23](https://github.com/sjoyal/iron-pong/issues/23)
  * Players can login / authenticate so that they can access the form fields on the game results submission page [#21](https://github.com/sjoyal/iron-pong/issues/21)
  * A player's authentication persists for set amount of time so that additional navigation and results submission can take place [#24](https://github.com/sjoyal/iron-pong/issues/24)
  * Players can log out so that they become unauthenticated visitors again [#25](https://github.com/sjoyal/iron-pong/issues/25)

#### Stretch
  * Players can comment on individual game results so that they can talk trash to other players
  * A player can update his/her profile with player information so the profile reflects desired bio details
  * Visitors can view a players bio so they can understand the challenges in playing that player
  * A visitor can create an additional cohort and the associated players to track the results within Iron Pong
  * Users can create a bracket (from selection of # of players) to randomly assign seeding during a tournament

#### Identified Rabbit Holes
  * How do I get a list of players that can play and results tracked (members of a cohort)
  * Calculating player stats for leaderboard
  * Sorting the leaderboard table without entire partial refresh
  * Setting authorization rules so that only members of a cohort can submit results
  * Users can only delete/edit game results that they submitted

#### Release Plan
  * [0.0.0--yak-shaving](https://github.com/sjoyal/iron-pong/milestones/yak-shaving)
  * [0.1.0--scaffolding](https://github.com/sjoyal/iron-pong/milestones/scaffolding)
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


