# Problem Statement:

The Low Budget LCS runs in houses and would like a way to streamline the process such that there is no bottleneck in organizing games. These responsibilities include:

- Announcing inhouses and scheduling when games are
- Gathering players
- Organizing players into teams, making teams fair, organizing players within teams into roles

We can accomplish this using a Discord bot in the #inhouses-channel and those with the inhouses role quite easily. Outlined ahead are a few ways to move forward to accomplish this.

## Option A:

Utilize the well-established inhouse bot https://inhousequeue.xyz to do the work for us. We would need to do the initial configuration but after that it should be self service.

- Inhouse queue bot works for multiple games - for League of Legends there is a role Q and a general Q available depending on the configuration. The bot can either put players into teams or assign captains and then a draft shall play out. It will create voice channels and move players into there automagically. After the game there will be a way to report the match results via a vote and that will determine the winner. Each Discord user has an MMR that is affected by whether they won or lost. There is a leaderboard available and various tools to see rivals (who you beat the most or lost the most to, tracks wins, win streaks etc.)

### Pros: Plug and play and forget about it, works well, other servers use it so should be pretty well defined usage wise.
### Cons: We can't interface with any LBLCS stuff or keep track of stats independently. Not as fun! 

## Option B:

Flesh out Todd's responsibilities to also serve out inhouse games on demand.

Basic design for the MVP is as follows 

<img width="756" height="565" alt="Screenshot 2025-08-05 at 6 59 53 PM" src="https://github.com/user-attachments/assets/72155d5f-2c04-40d0-bb84-ddb532275bc9" />

We'll begin with the barebones - a queue, organizing players into teams, and tracking players W/L

We can then extend this / make as many cosmetic changes as we want. 

Future improvements include:

- Consistent Queue (queue up when you want to)
- Role queue
- MMR is taken into account
- LBLCS cosmetic spice
- Schmeckle giveaway?
  - To have parity between stream elements loyalty points / whatever we use we can have a twitch reward that converts twitch channel points into schmeckles

Open Questions:

- Can we interlink this with any existing infrastructure (A Dennys event for inhouses and get tournament codes / automatic stats???)?
- What UX flow would be good to have?


## Pros: LBLCS will own this process from start to finish, can extend / customize anything to our liking
## Cons: Will take developer time and upkeep. Will not be as fleshed out as other products from the start. 

End goal: Hit the whip and nae nae same time