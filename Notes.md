### General Notes

* To develop for the Duckiebot you WILL want a linux computer (I don't know if a MAC would be easy enough).
  * You might be able to get a virtual box working, but from my experience it is a pain. If you are on Windows, I suggest trying something like Wubi, or using one of the lab's ubuntu machines if you don't want a full dual boot system (although I don't know if Wubi still works for newer versions of Windows)
  * You will probably want the DuckieRR workspace on your computer to be inside of a python virtualenv, and note that the install script will not actually work for general computers, as some of the dependencies are raspberry pi only (hardware specific). 
* The install script should completely install DuckieRR onto a Duckiebot, however, there are some caveats.
  * I have never actually tried the full install script on a new duckiebot yet. There are probably things that don't work or are missing since I installed on top of the ROS workspace install.
  * You can have both the ROS workspace and DuckieRR on your Duckiebot, but once you install DuckieRR, most of the ROS workspace will stop working
    * Causes: I used an upgraded OpenCV version and installed it globally (i.e. it /usr/lib/ or /usr/local/lib) so OpenCV incompatibilities break some things. I also inadvertently named some python modules exactly as they are named in the ROS workspace. ROS keeps all of its modules separated, but I installed mine globally so ROS (or any python) tries using them instead of the local (ROS friendly) versions and breaks.
    * Possible Fix: put the entire workspace into a python virutalenv and then always remember to activate it. This will fix most of the python issues (I think including python OpenCV issues) I'm not entirely sure how to set everything up so that C++ libraries and headers don't need to be installed globally to be used as dependencies... 
* AR Tags are still missing completely from DuckieRR
  * AR Tags run VERY slowly from the ROS implementation, even though it is written in C++. 
  * Some students last semester reported that the [Hampy Library](https://github.com/pierre-rouanet/hampy) in python was fast and easy so my plan was to look into wrapping that in a Robot Raconteur service
  * It doesn't appear to do the full coordinate transformation, just tag identification / localization in the image, so that may need to be added (or make use of the Ground Projection Node)
* I have still been working on Lane Line info, and haven't totally gotten everything working I don't think.
  * This is a great candidate for replacing the algorithm as I believe there are many other ways to do this and the bayesian grid filtering approach seems fairly complicated.
  * You may have noticed that I created a 'Launch File' and experimented with launching multiple nodes at once ('LaunchLaneInfo.in.py') This was the intended goal, but currently it doesn't work as I want. I wanted something like this so that the user does not have to go and launch all of them manually.. but because they aren't started as separate processes it really slows everything down to do it this way. If you try launching each of them separately you will see a higher throughput.
  * LaneInfoNode.py is an attempt to remove the three levels of nodes and combine the functionality necessary for lane info into only one node. This still isn't fully fleshed out as it seems like the acquired latency continues to increase the longer it runs which makes it seem like it is processing really 'old' images. This also loses the advantage of the ground projection node being usable for other things... (the line detector node wasn't really used for anything else)

