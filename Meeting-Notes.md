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

### Wednesday (01-03)
During the stand-up, everyone sent an update message on whatsapp:
* Chris: I start working on the dummy nodes today. Will make a simple docker setup that runs a few python nodes that advertise themselves in the ipv8 community. I have 1 small question, is there already a format for the content discovery messages? Would be nice if the dummy nodes also send that I think
* Juno: I haven't done much (as planned), as I was busy with other courses / have time later this week. I'm sitting in the lecture currently and will ask about the pipeline issues during the break though. A: They were already aware of the issue, GitHub secrets are not available through forks of a repo so it can't find the keystore to sign the APK with, they told me we can expect a fix for it soon  probably today
* Alex: I looked into how other projects implement transactions and wallets and found some example in the code. However i m a bit confused regarding when to create a wallet for a peer. Cuz if I create it when a peer connects to a community then their balance will reset every time. So basically I guess I need to identify which peers dont already have a wallet and make one for them.
* Chelsea: Update on my side, I tried writing a script that creates torrent files from normal video files! Will finish that and look into uploading/downloading later.
* Floor: The idea was to use the walkTo function in Community, however when using this function peers that are not on the DeToksCommunity overlay are also contacted. Since our project should be limited to our community, it is best to use more specialised functions. For this, I started looking into the FOCCommunity, where they have an informAboutTorrent function. The exchange for now will mostly depend on the name of the torrent itself. The FOCCommunity uses a magnetLink and hash, but I think for the basic version we want to make a referral to just the name of the torrent file is enough for content discovery. Next, I will be looking into their gossiper code in the FOCCommunity to have full content discovery.

### Friday (03-03)
This was mainly a work meeting. Juno and Chris discussed a bit on the recommender:
The depth/direction of the recommender is unclear. How do we obtain certain properties (e.g. "the video is about cats") from a video when they upload it without explicitly asking for this from the user. Or, do we want to build a recommendation system based on the taste buddy concept where users are grouped in virtual communities based on their interests?
Also, it's hard to find the properties or signs that a video might go viral. Say, a two new videos are uploaded and they get the tags "cat" and "wall" respectively. Now, another user might see these two videos, and will somehow have to decide which of the tags might be better to invest in.
Alternatively, maybe we can make some social distance metric between users and see whether this video might be popular in its local clique of people with similar interests.

## Sprint 3 (06-03/13-03)
### Monday (06-03)
Updates were discussed:
Sprint 2 issues:
* [#1](https://github.com/ChrisSBras/trustchain-superapp/issues/1): 20 Small Swarms - Assigned to: Chelsea. Update: Tried implementing a simpler version of the download function from TorrentEngine in trustchain.musicdao in trustchain.detoks. Right now, I have a problem with `sessionManager.fetchMagnet(magnet, 10)`, since it always returns null, so the program cannot continue.
* [#3](https://github.com/ChrisSBras/trustchain-superapp/issues/3): Token Transactions - Assigned to: Alex. Update: Implemented a basic wallet and transaction over ipv8. For now to test it I call the sendToken function inside the walkTo function and peers trade one coin between each other. [Code](https://github.com/Tribler/trustchain-superapp/commit/ca46a7dc4f944df6029aa6d7de0c8d86a9c9eceb)
* [#5](https://github.com/ChrisSBras/trustchain-superapp/issues/5): Basic Content Discovery - Assigned to: Floor. Update: A small gossiper was implemented for the exchange of torrents. The branch still needs to be tested with peers having different torrents to ensure the torrent downloading is working. So, currently waiting on [#1](https://github.com/ChrisSBras/trustchain-superapp/issues/1). The gossiper attempts to send all the known magnet links to a random peer on the network every 4 [seconds.] [Commit](https://github.com/Tribler/trustchain-superapp/commit/1390ad59946a490ce544b09e5390349b5a5050aa)
* [#6](https://github.com/ChrisSBras/trustchain-superapp/issues/6): Simulate a Community - Assigned to: Chris. Update: For the dummy peers a python implementation was made. These will be used to quickly set up a larger network for testing purposes without having to run the app on multiple emulators/devices. The dummy peers do discover the app running in the emulator at the moment, but for some reason the app does not discover the dummy nodes. [Code](https://github.com/ChrisSBras/trustchain-superapp/blob/dummy_nodes/util/communitysim.py)
* [#7](https://github.com/ChrisSBras/trustchain-superapp/issues/7): Coin Toss Recommendor - Assigned to: Juno. Update: I set-up a very basic skeleton for the recommender and did a small write-up with ideas in my issue.

Next sprint goals were addressed by Pouwelse:
* Floor: good start! Try making to more functional and work with 20 test swarm. Real content discovery. For test purposes: [256 live Creative Commons audio swarms](https://github.com/brian2509/pandacd-scrape/blob/master/export/220408/assets/output.csv).
* Chris: meaningful goal of getting 3 emulated IPv8 peers going inside a single community. Try 100 peers in a local community with hard-coded port to discover eachother.
* Juno: indeed, not video analysis, but classical collaborative filtering. Feel free to ignore privacy for now and share raw ClickLogs in your approach. You can integrate content discovery and content recommendation. One gossip message: magnet link, swipe time (1 second, watched 5 times), signature (collect in bulk to support offline peers). Generate 100 fake test profile?
* Alex: try to do a Pull Request of most basic gossip IPv8 community, basic wallet, and 1 single transaction for every new peers you meet. ?
* Chelsea: please make a progress bar for the download swarms. With DHT bootstrapped, number of discovered peers, got .torrent, first MByte, PEX peers, etc. Please find big test swarms. Goal: user feels the phone is working very hard.
Next meeting is on Wednesday 08-03, in the morning for the daily stand-up, and in the afternoon for a work meeting.

### Wednesday (08-03):
Everyone worked on their individual issues. Some updates:
Wednesday working session update:
* [#1](https://github.com/ChrisSBras/trustchain-superapp/issues/1): 20 small swarms, assigned to Chelsea, now reassigned to Floor. 20 videos have been retrieved, and converted into torrent files. Also a python script was created to enable this conversion ([code](https://github.com/Tribler/trustchain-superapp/commit/bd8f42daf66ff7b5e1075b031b4e36c167375ff4)). The torrent files work in bittorrent, but will not run in the superapp. This might be a problem in the python script, or amount of seeders, since the python script makes it that there would only be 1 seeder. Since Chelsea has to still work on the loading bar in the app as well, Floor will continue with this issue of retrieving more torrent files and making sure they run in the superapp as well.
* [#3](https://github.com/ChrisSBras/trustchain-superapp/issues/3) Token Transaction, assigned to: Alex. Regarding the wallet, I am working to separate the code a bit and I still have to check if it works with the gossip community.
* [#5](https://github.com/ChrisSBras/trustchain-superapp/issues/5): Basic Content Discovery, assigned to: Floor. A [pull request](https://github.com/ChrisSBras/trustchain-superapp/pull/8) has been opened to merge the gossiper. It sends one random magnet link every 4 seconds to a random peer. The receiving peer downloads and can view the video in the app after receiving the gossip. Waiting on an email from Pouwelse to see if any more functionality is expected.
* [#6](https://github.com/ChrisSBras/trustchain-superapp/issues/6) Simulate a community, assigned to: Chris. The dummy nodes seem to work with real phones, still not with emulator for some reason. Also, when running the dummy nodes in another community the peers are discovered. So, the issue might be specific for our community only. Looking into this.
* [#7](https://github.com/ChrisSBras/trustchain-superapp/issues/7) Coin Toss Recommender, assigned to: Juno. Discussed with Pouwelse to structure the recommendation profile as a list of magnet links with some parameters stuck to it (watching time, engagement(?), freshness(?)) and to see whether we can get anything to work which is better than coin toss. The input to the recommender should thus not be a list of magnet links but a list of profiles and a basic class for the profile should be added.
* [#9](https://github.com/ChrisSBras/trustchain-superapp/issues/9) Progress bar for download swarms, assigned to: Chelsea. Starting to work on that from tomorrow.

## Sprint 4 (13-03/20-03)
### Monday (13-03)
The team posted updates before the meeting with Pouwelse:
Update:
*  Floor: At the start of the week I finalised the gossiper by having it send only one magnet link at a time, and fixing a downloading issue. The gossiper was then [merged](https://github.com/ChrisSBras/trustchain-superapp/pull/8) closing issue [#5](https://github.com/ChrisSBras/trustchain-superapp/issues/5) of Basic Content Discovery. Then halfway into the week I was assigned to issue [#1](https://github.com/ChrisSBras/trustchain-superapp/issues/1) where I discovered that the downloading didn't work because when we change the default torrent file it only contains one video, and it needs to contain at least 2 ([code](https://github.com/ChrisSBras/trustchain-superapp/blob/master/detoks/src/main/java/nl/tudelft/trustchain/detoks/TorrentManager.kt#L119)). It would be better if multiple torrent files can be pulled from raw without hardcoding. This is what I am currently trying to achieve by reflection, but this is not working yet. Finally I am also assigned to [#12](https://github.com/ChrisSBras/trustchain-superapp/issues/12) the extended gossiper. Here I will work with Juno to add useful metrics for the recommender to the gossiper.
* Chris: I added a [PR](https://github.com/ChrisSBras/trustchain-superapp/pull/10) for the dummy nodes (issue [#6](https://github.com/ChrisSBras/trustchain-superapp/issues/6)). They now seem to work and will send a random torrent magnet link to their peers every x seconds. You can easily specify from the commandline how many nodes you want to spawn.
* Alex: I made a [PR](https://github.com/ChrisSBras/trustchain-superapp/pull/11) for the wallets (issue [#3](https://github.com/ChrisSBras/trustchain-superapp/issues/3)). I wanted to make a pr for the bigger branch however the pipeline failed so I was a a bit unsure if I should do it or not, I ll ask today.
* Chelsea: I implemented a really basic progress bar for downloading swarms, but it's only using dummy data for now, so not committed code (issue [#9](https://github.com/ChrisSBras/trustchain-superapp/issues/9)).
* Juno: I implemented profiles/time tracking for how long a video has been watched for but it isnt free of bugs so I will wait with making a pr (issue [#7](https://github.com/ChrisSBras/trustchain-superapp/issues/7)).

During the meeting with Pouwelse next steps were discussed:
* Still in progress: receive 1 or any amount of magnet links via gossip; then download some
  * add any torrent to the potential videos
  * select some videos for downloading
  * inspect download progress and adjust if swarms are stuck, dead or finished.
  * Static list of 20-ish hard-coded torrent in order to bootstrap quickly
* Juno time tracking in progress. Usual bugs, aiming for finishing in couple of days. Has some profiles. Towards a non-private ClickLog and local database with aggregate watching time. Then its getting ready for final step of investment yield.
* Basic protocol design suggestion: continous gossip within IPv8 of ClickLog. You meet a new Ipv8 peer, push them a few random signed ClickLog entries. Maximum UDP packet payload: 1500 Byte, minus headers.
* Chris: 1 IPv8 community, cmdline version. No needs for full-blown Android emulator. work, can see real phone.
* Chelsea: in progress. Dive deep into Libtorrent stats and debug please. Events versus polling. Note, MusicDAO has displaying of DHT debug info and 2 second refresh.
* Alex: sqlite checkout and trustchain. Ready for profit!

After the meeting concluded the team agreed to review the open PR's, leave a comment when reviewed. The last to review will merge the PR if approved by all. Floor noted that most of the torrent downloading in the list was already functional, so a new PR will be opened soon to complete this task.  Furthermore, Floor and Chris will discuss with Juno on Wednesday what task they can work on for the recommender, gossiping, for the dummy notes or other. 

The daily stand-up will be during the working session on Wedneday instead of during the lecture.

### Wednesday (15-03)
Juno and Floor discussed the concept of the recommender, and how it corresponds to the yield prediction. Recommender and yield prediction will have a lot in common, however it is viewed from a different perspective. The recommender views it from the peer's perspective, considering the videos that it hasn't watched and which it would likely want to watch. Whilst the yield prediction views it more network-wide (as far as the peer has a view on this), where the taste of the peer isn't as important as much as just what is popular in the network as a whole, including watched and unwatched videos. Still it is better to keep the recommender and yield prediction modular, so it will be easier for groups in the future to add to it as well.
This discussion resulted in a list of next steps for the recommender and yield prediction:
* Sharing profile entries between peers (gossiping)
* Implement an algorithm for sorting the list of profiles based on yield prediction
* Create some kind of framework for keeping track of watched/unwatched videos
* On the long term we should think about what fields we can add to the profiles (e.g. engagement, followers of person posting), how we can detect when to stop investing in a video and how to add some randomness to the video selection (probability-based selection of unwatched videos).
* How to seed a video.
* How to possibly use the recommender for yield predictions.

Furthermore, Floor tried to run the dummy nodes for the open PR. For this specifically libsodium was a dependency that is not as easy to download on Windows. Since Chris also does not want to do this on his desktop at home he decided to make a docker container for the dummy nodes to make it easier to run (issue [#18](https://github.com/ChrisSBras/trustchain-superapp/issues/18).

Update on the issues:
* Floor: Concluded that it is best to share the 20 torrents through the dummy nodes, since these dynamically select a couple torrents to boot with. This is better for testing purposes than hardcoding all 20 torrents in the superapp. This has been added in the [dummy node merge](https://github.com/ChrisSBras/trustchain-superapp/pull/10). This closes issue [#1](https://github.com/ChrisSBras/trustchain-superapp/issues/1). Now going to work on extended gossiper that shares if a video was watched, how long it was watched, and processes this into the profiles in the recommender (issue [#12](https://github.com/ChrisSBras/trustchain-superapp/issues/12)).
* Juno: basic recommender is ready and pull request was opened. Further going to work on building a basic framework for the recommender by separating watched/unwatched videos and implementing an algorithm to sort unwatched videos for recommender (issue [#14](https://github.com/ChrisSBras/trustchain-superapp/issues/14)).
* Chris: Change dummy nodes to run in docker container to make it easier to run (issue [#18](https://github.com/ChrisSBras/trustchain-superapp/issues/18)). Extending the dummy nodes with the recommender functionality (issue [#15](https://github.com/ChrisSBras/trustchain-superapp/issues/15)). Also, updating with the extended gossiper once that is uploaded next sprint [#16](https://github.com/ChrisSBras/trustchain-superapp/issues/16). 
* Alex: Working on moving from ipv8 community to Trustchain Community to be able to store transactions in SQLite database (issue [#17](https://github.com/ChrisSBras/trustchain-superapp/issues/17)).
* Chelsea: moving the progress bar from MainActivity to DeToksCommunity. Specifically linking it to the discovered peers (issue [#9](https://github.com/ChrisSBras/trustchain-superapp/issues/9)).

The team agreed to look at the open PR's by Thursday night, so that these can be merged. The next meeting is next Monday (20/03). The team will stay in contact over whatsapp.