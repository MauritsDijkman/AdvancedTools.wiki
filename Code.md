***

### FPS Noter
For collecting the results of the average FPS, I wrote a script that does this job for me. The FPS counter that comes with the Viking village asset stores all the FPS values in the list of this script. When the given time has passed, the average FPS, total values of FPS measured and all FPS values individually are stored in a text (.txt) file. After this, the application is closed (only works with builds). For the code, see figure 1.

![Figure 1 - FPSNoter script](https://user-images.githubusercontent.com/78701018/162825539-5fd91d4b-7b53-4f83-8489-5458d547aab0.png)
> _Figure 1 - FPSNoter script_


### Triangle Noter
To collect the average, maximum and minimum amount of rendered triangles. I used a script similar to the FPSNoter script. This script takes the triangles from the UnityStats and stores them into an Excel (.csv) file. After the given seconds the total amount of triangle values, all values individual, the average amount, the maximum value and the minimum value is stored. The code runs how any times it has been said to do. So I can say create a file every 69 seconds 5 times. See figure 2 for the code.

![Figure 2 - TriangleNoter script](https://user-images.githubusercontent.com/78701018/162827673-3ce29f6e-76ff-46b1-a1fc-f66255342086.png)
> _Figure 2 - TriangleNoter script_


### Object Counter
To measure how many object the Occlusion Culling needs to check, I wrote a small script that counts all the object with the given string. In the scenes with Occlusion Culling I put the tag 'Environment' on every object that was in the bake of the Occlusion Culling. For the code, see figure 3.

![Figure 3 - ObjectCounter script](https://user-images.githubusercontent.com/78701018/162828105-8c44ae11-0cc8-4f28-815a-5d9143daf8ce.png)
> _Figure 3 - ObjectCounter script_

***