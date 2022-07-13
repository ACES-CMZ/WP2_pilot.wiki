
***
# Getting started with GitHub
***

The first thing you need to do is create a fork of the WP2 pilot repo, by clicking on "Fork" in the top right of the main repo...

![image](https://user-images.githubusercontent.com/11787340/178730681-8af4de55-3b60-4940-958d-42d3d8d58d5d.png)

Next clone your own repo by clicking on "code" and copying the URL...

![image](https://user-images.githubusercontent.com/11787340/178731149-506b9935-867f-49a2-b510-d864fc1c0b04.png)

Head to a location of your choice and type...

`git clone [copied URL]`

Next we want to add the upstream URL. To do this, first type...

`git remote -v` 

and you should see something like...

`origin	https://github.com/jdhenshaw/WP2_pilot.git (fetch)` <br>
`origin	https://github.com/jdhenshaw/WP2_pilot.git (push)`

then add the remote upstream by typing...

`git remote add upstream https://github.com/ACES-CMZ/WP2_pilot.git`

Typing `git remote -v` again, you should see something like the following...

`origin	https://github.com/jdhenshaw/WP2_pilot.git (fetch)` <br>
`origin	https://github.com/jdhenshaw/WP2_pilot.git (push)` <br>
`upstream https://github.com/ACES-CMZ/WP2_pilot.git (fetch)` <br>
`upstream https://github.com/ACES-CMZ/WP2_pilot.git (push)`

That's it - you should now be set up!
