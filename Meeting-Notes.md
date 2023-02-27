On this page, meeting notes will be kept.

# Meeting Notes
## Sprint 2 (27-02/05-03)
### Monday (27-02)
First the team met at 10:45 to give updates about the project. Jitsi was giving some technical issues, making it harder for some team members to join. In the meeting it was discussed that the pipeline was still failing, and that we should ask Pouwelse about what could be causing this. It doesn't seem to be connected to the code, but more likely a problem that was caused by forking the project. Issue [peer discovery on IPv8](https://github.com/ChrisSBras/trustchain-superapp/issues/2) was merged. Issues [20 small swarms](https://github.com/ChrisSBras/trustchain-superapp/issues/1), and [token transactions](https://github.com/ChrisSBras/trustchain-superapp/issues/3) remain open. 

At 11:00 the team had a meeting with Pouwelse. During the meeting Floor was tasked to write an update in the projects' [tag](https://github.com/Tribler/tribler/issues/7294), which we should now write an update in every week. 
Several questions were asked, namely:
* What token are we supposed to use for token transactions? A: A basic token skeleton can be used by looking at other projects and possibly duplicating code from there. The token should be based on TrustChain ([trustchain docs](https://github.com/Tribler/kotlin-ipv8/blob/master/doc/TrustChainCommunity.md)). 
* What can we do with the pipeline failing? A: It seems to be due to the project being forked, and then not having access to certain keys. Ask on Wednesday.
* Does the project need a video recommender? A: For now we can make a basic video recommender, for a 50/50 coin toss. Possibly later we can extend this since then the yield predictions become more accurate.
* What is meant by the 20 torrents? A: Bittorrent swarms, so files (updated in original issue)


The next sprint goal was also set in the [tag](https://github.com/Tribler/tribler/issues/7294).

At 11:45 the team had another meeting. During this meeting the team agreed to more clearly do a division of tasks, as well as set deadlines. Other basic rules that were agreed to were:
1. Everyone needs to clearly document in their issues what progress was made so there is no more duplicated efforts. Also so that the team can see what it is you are working on.
2. The team also agreed to document meeting notes on the GitHub wiki page.

The sprint goal was also divided into 5 issues:
* [#1](https://github.com/ChrisSBras/trustchain-superapp/issues/1): 20 Small Swarms - Assigned to: Chelsea 
* [#3](https://github.com/ChrisSBras/trustchain-superapp/issues/3): Token Transactions - Assigned to: Alex 
* [#5](https://github.com/ChrisSBras/trustchain-superapp/issues/5): Basic Content Discovery - Assigned to: Floor
* [#6](https://github.com/ChrisSBras/trustchain-superapp/issues/6): Simulate a Community - Assigned to: Chris
* [#7](https://github.com/ChrisSBras/trustchain-superapp/issues/7): Coin Toss Recommendor - Assigned to: Juno

Furthermore, the team decided to do a weekly stand-up meeting every Wednesday during the break of the Blockchain Engineering lecture, to have a weekly meeting where everyone can work together on campus on every Wednesday from 15:30-17:30, except for this week for which it is on Friday 15:30-17:30.