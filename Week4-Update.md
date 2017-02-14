This week I function the particle filter with the implement of action model and sensor model. But still I have to tune the parameter to make the performance much better.

![](Week Update/Week4 Update/1.png)
![](Week Update/Week4 Update/2.png)

Particles sampled by action model. From this we could find the action model work, particles could be sampled by odometry information. Also they could converge because of the particle filter.

![](Week Update/Week4 Update/3.png)
![](Week Update/Week4 Update/5.png)
The pic above show the loop closure performance, we could see there is some drifting of the map so that it contains two walls on the picture, more work has to be done next week for fixing this problem.