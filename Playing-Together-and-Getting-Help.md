# Playing together and getting help

A shared factory works well here. One player can set up the water and power while another brings home materials. Decide who’s on your **FTB team** before you start a boss encounter, then make sure the team gets the kill. That lets a Warden or Wither victory open the way for everyone who shares the gate.

NPC progress works differently. You can split the material gathering and visit the same homes, but each player needs to accept and finish their own requests. A teammate can help fill the memorial altar. The final knife offering and the record of awakening belong to the player doing the ceremony.

## Host your own game

For a dedicated server, use the **server pack** that matches your client version from the project’s Files page. Extract the server pack into its own folder. Use **Java 17** and the supplied `start.bat` on Windows or `start.sh` on Linux. Read the Minecraft EULA before accepting it. Wait for the server to finish starting before connecting with your matching CurseForge profile. [CurseForge files](https://www.curseforge.com/minecraft/modpacks/outlandish-revelations/files)

For updates, stop the server and back up the world and server folder first. Pay particular attention to the pack’s configs when migrating. An older custom config can carry different relic settings. In 6.0 the host can tune relics in `config/or_creative_guard/common.toml`; restart after editing it.

## When something gets stuck

| What you see | What to check first |
| --- | --- |
| **A portal won’t let me through.** | Run `/orprogress` and read the gate message. Check whether the Warden or Wither was summoned for your current team and who got the kill. Twilight opens after a successful End visit. |
| **An NPC opens its shop.** | Hold the **Scroll of the Unfinished Promise** in your main hand and use it on the named story NPC. On a dedicated server, check that the server and client are running matching 6.0 files. |
| **My Deliveries is empty.** | Accept a request from a story NPC first. Open the journal with the scroll in your main hand while sneaking and looking into empty air. Talk to the NPC with the scroll to save a location. |
| **The quest won’t take my item.** | Open the task and check the variant, quantity, and prerequisites. A fluid sample or advancement task needs its own action. |
| **The altar is full but the offering hasn’t counted.** | Check that it’s the memorial’s Tier 1 altar, both relics are on it, and you’re nearby in Survival. For the third fill, look for the message accepting your personal knife offering. |

If you still need help, tell us which pack version you’re playing, whether it’s singleplayer or a dedicated server, and what you did just before the problem. For a join crash, the client and server `latest.log` from the same attempt are more useful than the last line alone. [Report a modpack issue on GitHub](https://github.com/TheRanker/Outlandish-Revelations/issues)
