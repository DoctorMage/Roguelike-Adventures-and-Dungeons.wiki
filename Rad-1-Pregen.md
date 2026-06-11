Rad 1 Requires you to use otg built in pregen using any other will cause world corruption

Built in map pre-generator allows you to generate chunks in a radius around spawn, eliminating world generation related lag. It's recommended that you pre-generate while not actively playing as running the pregenerator is intensive.

To open map pre-generator screen press 'O' button while in-game. 
(You must be a server operator to do this)
It's highly recommended to create a ⁠backup of your world before doing it. 

**Pregen is suggested for servers with high consistant player counts (4+)**

**While Pregen is occuring no one should be on the server to prevent any issues as this is an intensive process**

# Pregen

In the window that appears you need to set your desired Pregenerator radius. And click Back to game button.

* Try with low numbers(10-15-20) first to see how your PC will handle it.

* Note thought, radius is defined  in chunks. So for example if you want to generate you world with 1000x1000 block size(from -500 to 500) you need to divide 1000/16 to get how much chunks you need to set.
![Pregen 1](https://github.com/DoctorMage/Roguelike-Adventures-and-Dungeons/assets/85318453/f739c8a1-0a68-4606-acc7-ffb4ab7f84aa)

* Reopen pre-gen screen and scroll down to see your current progress.
![Pregen 2](https://github.com/DoctorMage/Roguelike-Adventures-and-Dungeons/assets/85318453/a0064dae-6198-4cd6-a2d4-f2923cb9462a)
* To stop current pre-gen set Pregenerator radius to 1 lower than the current progress it reached and restart your world.

(example if pregen reached 401 and you wished to stop it you would have you set radius to 400)

It's also highly recommended to completely restart Minecraft after pregen is finished.

# Notes

If your doing a large pregen number its reccomended to keep and eye on ram usage and restart the server every so often

Keep an eye othe process whil its occuring

Avoid doing to high amounts as it can cause issues