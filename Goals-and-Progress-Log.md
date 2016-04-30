Perhaps this will be helpful (if nothing else in getting the ball rolling on a well used wiki page).

We can easily delete this if it ends up being unnecessary. 

Initial Goals:
* Create initial environment (ie solar system).

>Planets to be considered: Mars, Earth, Venus, Mercury.

>Stars to be considered: Sun.

Things to have for initialization:

- [x] Planet masses.

- [x] Planet orbital velocities.

- [x] Planet radii from Sun.

- [ ] Planet radii of themselves?

- [x] Planet orientation in the ecpliptic plane?

- [x] Solar Mass

---
**4/30/16 -- Ashley**
Began putting together information and organization for poster and abstract paper.

---
**4/26 - 5/1 -- Team**
Worked to get a healthy, Earth-threatening trajectory of Rama. Incorporated the use of VPython to visualize the scenario. Cleaning up and re-arranging of code to have flow run smoothly. Preparations to organize everything for submission.

---
**4/25/2016 -- Ashley/Andy**
Put together the rough organization of the Rama trajectory. We have a working hyperbolic orbit!
The next step is to ensure it's trajectory is adequate and concerning to the humans of Earth.

---
**4/24/2016 -- Team**

We got together as a team today and looked over our progress and next steps. We began and mostly finished cleaning up the procedures to propagate the planets in their correct orbits, inclinations etc. We started looking into what it will take to have Rama travel through the system in a hyperbolic orbit instead of parabolic like the planets.
Discussed the next week and when we want to start working on the poster and presentation.

---
**4/17/16 -- Andy**

After our work this week and yesterday there are some bugs to squash:
>The calculations don't consider the change in orbit velocity which leads some of the orbits to either be highly out of the ecliptic plane, or thrown out of solar system in general.

Considering that Rama will only be in the solar system for ~ 8 years it may be economical to adjust the scenario to planets restricted to the same plane, and maybe just Jupiter, Mars, Earth, Venus, Mercury.

---
**4/10/15 -- Andy**

Worked with the functions Jordan has written to present the orbits of considered planets over 240 years. Only in 2D. Eris is really far away!

---
**4/9/16 -- Jordan**

I've worked on the code a little bit and found a few errors that were stopping us from getting anything decent. I used the Uranus and Neptune values from the hw and it looks like they produce stable orbits. I've been looking around the JPL website and I also think I've figured out a way of getting the other planets working right.

---
**4/7/16 -- Andy**

I have added a directory/folder to the ```master``` branch. It currently only contains the solutions posted to our hw06 assignment. I think this will be helpful in getting some of the orbits set. I also made a branch for myself but I think we should discuss if this is a good idea or not since I worry it will alienate us from working together on the same code? Maybe we just communicate on what is pushed to master branch and then we all pull from that as well? We shall decide!