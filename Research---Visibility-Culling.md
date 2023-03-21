***
# Evaluation Proposal
### Proposal
**The evaluation proposal that I proposed to my teacher was:**  
"Implement View-Frustum Culling (VFC), Occlusion Culling (OC) and Back-Face Culling (BFC) into a Unity project and compare the FPS using different scene sizes for its properties."  

**The response my teacher gave me was:**  
"I think that should be fine, but VFC is the only one that I think you can more reliably do. Unity already does VFC and BFC. BFC you cannot really implement because you would need to remove triangles from the mesh and I don't think Unity allows you to. Occlusion Culling is a property in Unity that you need to turn on/off and bake. What you could do is implement VFC and make tests with different scenes and other aspects of OC. Also, you could play with multiple types of shaders, marking objects statics, marking lights, and so on."


### Chosen test setup
When looking at the suggestions my teacher gave me, I chose to test VFC and OC with different types of lighting and marking objects static.  
View Frustum Culling is already implemented in Unity by default. There is not really anything that can be changed about that type of culling.  
Occlusion Culling is a property that needs to be baked, but the values about what and how can be changed for this type of occlusion.  
To test the different types of lighting and marking objects static, I decided to import the [Viking Village URP](https://assetstore.unity.com/packages/essentials/tutorial-projects/viking-village-urp-29140) (Figure 1) created by Unity. This package consists out of a scene that represents a Viking village. The package also comes with lighting settings and objects being marked static. I can use the given lighting settings to bake different types of lighting and the objects being marked static for Occlusion Culling.  
To know more about Occlusion Culling I watched [this](https://youtu.be/OmuQmydipGg) YouTube video that explains the usage and different aspects of Occlusion Culling and read the [Unity Documentation](https://docs.unity3d.com/Manual/OcclusionCulling.html) about Occlusion Culling. I also read the [Unity Documentation](https://docs.unity3d.com/Manual/UnderstandingFrustum.html) about View Frustum Culling.


### What I want to test
The reason I want to test this, is because during projects there is always a discussion about the usage of baked lighting and Occlusion Culling. To get rid of those discussions once and for all I want to test the following aspects:
* How much influence (baked) lighting has on the amount of frames per second
* How much influence (baked) lighting has on the amount of rendered triangles
* How much influence (baked) Occlusion Culling has on the amount of frames per second
* How much influence (baked) Occlusion Culling has on the amount of rendered triangles  

My research will be mainly focused on lighting in combination with Occlusion Culling. Almost all game engines have a lot of options regarding lighting and Occlusion Culling. For example; Unity ([Lighting](https://docs.unity3d.com/Manual/LightingOverview.html) & [Occlusion culling](https://docs.unity3d.com/Manual/OcclusionCulling.html)) and Unreal Engine ([Lighting the Environment](https://docs.unrealengine.com/4.27/en-US/BuildingWorlds/LightingAndShadows/) & [Visibility and Occlusion Culling](https://docs.unrealengine.com/4.27/en-US/RenderingAndGraphics/VisibilityCulling/)).  
To get results, I wil measure the average FPS and average triangle amount in each test scene. In the end I will compare all the results. My test setup is (lightly) inspired by the setup from [this](https://doi-org.saxion.idm.oclc.org/10.1134/S0361768820070038) (Article 1 under 'Sources') research paper. This paper does research with an Occlusion Culling Algorithm based on Software Visibility Checks. This research paper was the closest to what I wanted to investigate.  


### PC specifications
I will use my laptop for testing the different scenes.
My laptop model is the [Lenovo Legion Y540-15IRH](https://www.lenovo.com/nl/nl/laptops/legion-laptops/legion-y-series/Lenovo-Legion-Y540-15/p/88GMY501214).

* OS: [Windows 11 Pro](https://www.microsoft.com/nl-nl/windows/business/windows-11-pro)
* CPU: [Intel Core i7-9750HF](https://ark.intel.com/content/www/us/en/ark/products/191046/intel-core-i79750hf-processor-12m-cache-up-to-4-50-ghz.html)
* GPU: [NVIDIA GeForce RTX 2060](https://www.nvidia.com/nl-nl/geforce/20-series/)
* RAM: [16GB (2x 8 GB) 2667 MHz](https://www.amazon.com/SO-DIMM-PC4-21300-2666MHZ-Memory-HMA81GS6JJR8N-VK/dp/B088PYSHWS)
* SSD: [Samsung SSD 970 EVO Plus 2TB](https://www.samsung.com/nl/memory-storage/nvme-ssd/970-evo-plus-nvme-m-2-ssd-2tb-mz-v7s2t0bw/)


### Project specifications
I will use the Unity Engine for creating and setting up the different scenes.  
* Hub Version: 3.1.1
* Editor Version: 2020.3.30f1
* License: Professional  


![Figure 1 - Viking Village URP created by Unity](https://user-images.githubusercontent.com/78701018/162592353-aebe5ab8-7bdc-4e26-95e6-329344c46ebb.jpg)
> Figure 1 - Viking Village URP created by Unity





***
# Culling Methods

### What are culling methods?
3D Objects in games consist out of little triangles. These triangles together give the shape of the object. The computer needs to calculate and show these triangles. The more triangles the computer needs to calculate, the slower the computer will perform.  
To make a game/application run better, some clever programmers came up with different types of culling methods. These methods remove triangles that are not visible for the camera from the calculations the computer needs to perform. With the number of triangles reduced, a computer will run the game/application better.  

There are three different methods of culling (most used);
* View Frustum Culling (VFC)
* Backface Culling (BFC)
* Occlusion Culling (OC)
  

### View Frustum Culling (VFC)
This type of culling method removes everything outside the viewing frustum. This means that every object that is not in the view of the camera (what the player sees), will not be calculated and shown in the game. In the Unity Editor, anything closer to the camera than the near clipping plane and anything farther away than the far clipping plane will not be rendered. For more detailed information about View Frustum Culling in Unity, I refer to the [Unity Documentation](https://docs.unity3d.com/Manual/UnderstandingFrustum.html) about View Frustum Culling.


### Backface Culling (BFC)
Backface culling removes all faces that are in the same direction as the viewer. If the viewer only sees the front of an object, the back is not rendered (calculated) by the computer.


### Occlusion Culling (OC)
This culling method removes all objects occluded by other object in front of viewer. 
This means that only the objects that are in view are rendered. These objects, in contrast to Backface Culling, are rendered totally. When an object overlaps another object totally in the view of the camera, the object that is covered totally will not be rendered. In the Unity Editor, when Occlusion Culling is enabled, View Frustum Culling is also enabled. For more detailed information about Occlusion Culling in Unity, I refer to the [Unity Documentation](https://docs.unity3d.com/Manual/OcclusionCulling.html) about Occlusion Culling.


![Figure 2 - VFC, BFC and OC](https://user-images.githubusercontent.com/78701018/162592222-006835f1-5be7-42f1-8522-629238fc66bc.png)
> _Figure 2 - VFC, BFC and OC_





***
# General test setup
For all my tests I will use the scene that comes with [Unity's Viking village](https://assetstore.unity.com/packages/essentials/tutorial-projects/viking-village-urp-29140) (Figure 1). When I test the impact of the original lighting in combination with Occlusion Culling, I will use the standard lighting settings that comes with the Viking village package (Left of figure 3). When I use heavier lighting, I use the lighting values from the original lighting multiplied by 2 (Middle of figure 3). The scene has also an animated camera and a first person controller. For my tests I will use the animated camera. By doing this, the tests will always be the same in terms of objects seen by the camera.  

For measuring the average FPS I wrote a special script that stores all the FPS values in a list. At the end of the given time, 60 in this case (duration of animation), the average of all the values in the list is calculated. The average fps, total FPS values measured and all FPS values are then stored in a text (.txt) file (Top right of figure 3).  

For measuring the average amount of triangles I also wrote a script that stores the amount of triangles as long as the given duration (69 seconds). After the given time, the average and all triangle values are put in an Excel (.csv) file (Bottom right of figure 3). The code from the scripts can be found under the code part of this repository. The scripts are located in Assets/Important/Scripts/SelfWritten. The script for the triangles can only be ran in the Editor, because it uses the UnityEditor code. That means that I won't have triangles values for the builds

To get reliable results, I will run every test 5 times. I will then use the average of those 5 tests as end results. To also get an insight in the difference between the results of a build (.exe) and the results in the Unity Editor, I will ran each test as a build (.exe) and in the Unity Editor. The resolution of the game view in the Editor is 1920x1080 and Vsync is turned off.


![Figure 3 - Setup Information](https://user-images.githubusercontent.com/78701018/162788978-e66e17c9-5519-4755-8a41-99b67cb43529.png)
> _Figure 3 - Setup Information_





***
# Big O Notation
I wrote a script that stores the amount of triangles during the test and prints the maximum and minimum triangles that were rendered. 60 times a second (Update function) the amount of triangles was put into a list of integers. At the end of the track the highest and lowest value was taken from this list and printed in a text (.txt) file.
* For test 1, the worst amount of triangles with OC would be around 16.1 million, the best amount would be around 4.7 million.  
* For test 1, the worst amount of triangles without OC would be around 16.5 million, the best amount would be around 4.7 million.  
* For test 2, the worst amount of triangles with OC would be around 63.4 million, the best amount would be around 4.7 million.  
* For test 2, the worst amount of triangles without OC would be around 63.7 million, the best amount would be around 4.7 million.  

I also wrote a script that prints the amount of objects the Occlusion Culling needs to check.
* For test 1, the worst amount of object with OC would be 1511, the best amount would also be 1511.
* For test 1, the worst amount of object without OC would be 0, the best amount would also be 0.
* For test 2, the worst amount of objects with OC would be 1511, the best amount would also be 151.
* For test 2, the worst amount of objects without OC would be 0, the best amount would also be 0.  

The reason why the best case is also the worst case, is because Occlusion Culling always needs to check if a GameObject is in view of the camera. The amount of GameObjects in the scene doesn't change.

For every object it needs to check if it’s in the view of the camera (check ones), so the notation would be F(N). N would be the amount of objects that need to be checked if they are in the view of the camera. Figure 4 shows how the graph of F(N) looks like. The max in our case would be 1511. To keep the graph uncluttered I took the values 1 to 21.  


![Figure 4 - Big O Notation](https://user-images.githubusercontent.com/78701018/162782282-b8ee6f4c-7401-4ed0-b008-306158eddf6a.png)
> _Figure 4 - Big O Notation_





***
# Test 1 - Setup
### Topic
For my first test I wanted to see the influence of baked lighting in combination with Occlusion Culling in Unity. To also test if the size of the light maps (quality of the lighting) influences the average FPS, I also did tests with heavier lighting. The heavier lighting has all values from the original lighting multiplied by two (Middle of figure 3). I will perform the tests as a build (.exe) and in the Unity editor. A small disclaimer; when occlusion culling is enabled, Cameras perform both frustum culling and occlusion culling (as stated in the [Unity Documentation](https://docs.unity3d.com/Manual/OcclusionCulling.html) about Occlusion Culling).

To test the impact of Occlusion Culling in combination with baked lighting, I created the following test scenes:
* No baked lighting and no baked Occlusion Culling
* No baked lighting and baked Occlusion Culling
* Baked original lighting and no baked Occlusion Culling
* Baked original lighting and baked Occlusion Culling
* Baked heavier lighting and no baked Occlusion Culling
* Baked heavier lighting and baked Occlusion Culling  


### Setup
For this test I use the Viking village scene in combination with the animation camera. I note the average FPS and the amount of triangles with the help of the scripts that I wrote. Every test will be ran 5 times.  

To store the average FPS and amount of triangles, I used the same script that I talked about in the general setup. I ran every setup 5 times. From the five values I took the average amount.

### Hypothesis
* Baked Occlusion Culling will increase the average FPS. This is because a lot of object don't have be rendered.
* Heavier baked lighting will be decrease the average FPS. This is because it will be harder to run high quality lighting.
* Baked Occlusion Culling will decrease the amount of rendered triangles with 25 percent in comparison with no baked Occlusion Culling. This is because View Frustum Culling is also applied, so Occlusion Culling will help, but not a lot.





***
# Test 1 - Results
![Figure 5 - Test 1 build results (Tables & Diagram)](https://user-images.githubusercontent.com/78701018/162765377-5702a927-70e4-42a0-9c7b-ba123a23ff61.png)
> _Figure 5 - Test 1 build results (Tables & Diagram)_

### Results build
As can be seen in overal overview in diagram 1 in figure 5, the test 'No baked lighting & Baked Occlusion Culling' has the highest average frames per second (FPS). 
On place two comes 'Original baked lighting & Baked Occlusion Culling' and on place three 'No baked lighting & No baked Occlusion Culling'.  

There is one issue with these test results. The results where gathered from a build of each scene. When an application (.exe for Windows) file is build in Unity, some magic is happening with the scenes that are selected for the build. This influences the performance of the scenes, so that many devices can run the application. This is good, but it also influences the average FPS. The FPS values will be higher than in the Editor. This is why I also ran the tests in the Unity Editor. The results I get from theses tests will be different and more useful than a build.


![Figure 6 - Test 1 editor results (Tables)](https://user-images.githubusercontent.com/78701018/162738019-6f4f7a2c-b41c-4f33-97ea-f6da595239a2.png)
> _Figure 6 - Test 1 editor results (Tables)_

![Figure 7 - Test 1 editor results (Diagrams)](https://user-images.githubusercontent.com/78701018/162738471-76ff7394-deb9-4362-9c9c-e0089cc0894b.png)
> _Figure 7 - Test 1 editor results (Diagrams)_


### Results editor
As can be seem in diagram 1 in figure 7, the tests ‘No baked lighting & Baked Occlusion Culling’ and ‘Original baked lighting & Baked Occlusion Culling’ have a shared first place when talking about average FPS. ‘Heavier baked lighting & Baked Occlusion Culling’ has a second place. In fact, all the results are quite close to each other. It is hard to point out a direct winner just because it has 1 FPS more. The conclusion I can draw from the results, is that baked Occlusion Culling always improves the FPS results. The improvement in not really high, but every frame more is always helpful. The difference between no baked OC (Occlusion Culling) and baked OC can be seen in the results.

It is interesting that ‘No baked lighting & Baked Occlusion Culling’, ’Original baked lighting & Baked Occlusion Culling’ and ’Heavier baked lighting & Baked Occlusion Culling’ have the same values. It should sound logical that no lighting would have the highest FPS, then original lighting and then heavier lighting.
When looking at the profiler during each test, I see no difference in the usage of the CPU between the different scenes. This is because the thing that I said at the start paragraph is not true. The values of the lighting only influences the time it takes for baking the lighting for the specific scene and the file size of the lightmap(s) itself. For example, it only takes around 4 minutes to bake the lightmaps when using the original lighting, but for the heavier lighting it takes around 14 minutes when using a RTX 3090 for both cases. The file size for the original lighting is 79,4 MB, for the heavier lighting that is 225 MB.  

When looking at the average amount of triangles, we can see in diagram 2 in figure 7 that baked Occlusion Culling always decreases the amount of triangles. The values for the scenes without baked Occlusion Culling are very close to each other. The values for the scenes with baked Occlusion Culling are also very close to each other. That is logically, because for every scene the amount of triangles is the same. From the results I can conclude that Occlusion Culling does help with decreasing the amount of rendered triangles. From the tests, baked Occlusion Culling decreased the amount of triangles from 11.9 million to 11.3 million. That is a decrease of 5,04 percent. The reason that it's not a lot, is because View Frustum Culling is also applied. Occlusion Culling only helps in this case for objects that cover other objects (see 'Occlusion Culling (OC)' under 'Culling Methods').

### Results hypothesis
When looking at the results I can say that my hypothesis is 66% correct.  
The results from the tests with baked Occlusion Culling are higher than the ones without. So that part of the hypothesis is correct.  
The heavier lighting did not really decrease the FPS a lot. It was lower then the other tests, but only with 1 or 2 FPS. So that is not really a big difference.  
The impact of the Occlusion Culling is only 5,04%. A lot lower then the 25% I predicted.





***
# Test 2 - Setup
### Topic
For my second test, I wanted to compare Occlusion Culling with realtime lighting in Unity. For this test I used the same setup as for test 1. I will do the tests as a build and in the editor itself. A small disclaimer; when occlusion culling is enabled, Cameras perform both frustum culling and occlusion culling.

To test the impact of Occlusion Culling in combination with realtime lighting, I created the following test scenes:
Realtime lighting and no baked Occlusion Culling
Realtime lighting and baked Occlusion Culling


### Setup
I used the Viking Scene and used the animated camera. I changed the directional lighting mode to ‘Realtime’. For the reflection probes I changed the type to ‘Realtime’ and the refresh mode to ‘Every frame’. In the quality settings of the project I also enabled ‘Realtime Reflection Probes’. Before I did the tests I ran the scene ones, so that the textures and lighting data could be loaded. 

To store the average FPS and amount of triangles, I used the same script that I talked about in the general setup. I ran every setup 5 times. From the five values I took the average amount.


### Hypothesis
* The FPS of the build will be a lot higher than the FPS in the Unity Editor
* Since performing runtime calculation for Realtime Lights might be costly, the FPS will be below 100 frames per second
* The tests with baked Occlusion Culling will have a higher frame-rate then the ones with no baked Occlusion Culling
* The scene with baked Occlusion Culling will have around 5 percent less triangles then the scene with no baked Occlusion Culling. This percentage is taken from the results of test 1.





***
# Test 2 - Results
![Figure 8 - Test 2 build results (Table & Diagram)](https://user-images.githubusercontent.com/78701018/162766912-3faaef80-21e5-4ead-83b5-86ea3a8cd007.png)
> _Figure 8 - Test 2 build results (Table & Diagram)_

![Figure 9 - Test 2 editor results (Tables)](https://user-images.githubusercontent.com/78701018/162766340-fbee2216-9e64-45aa-a8c5-0270e8c99b02.png)
> _Figure 9 - Test 2 editor results (Tables)_

![Figure 10 - Test 2 editor results (Diagrams)](https://user-images.githubusercontent.com/78701018/162766372-78fb86a5-95aa-4fed-98ad-22b1c9a8d562.png)
> _Figure 10 - Test 2 editor results (Diagrams)_


### Results
As can be seen in diagram 1 from figure 8 and 10, the average FPS of the realtime lighting from the build and the editor differ a lot. This is due to the fact that a build has less to calculate than the version played in the editor. Performing runtime calculations for Realtime Lights might be costly, especially in complex scenes or low-end hardware. The Viking scene is a very complex scene with a lot of different models, textures and shaders. You can see the impact of realtime lighting in the overal average FPS of the editor tests from test 1 and 2.
The other reason the tests with the build has more FPS than the tests in the editor, is that builds almost always have more FPS in comparison with tests played in the editor (see the 'Results build' from 'Test 1 - Results' for more information).

As for the graphics, the scene uses a Universal Render Pipeline Asset. This asset manages graphics quality, lighting, shadows, post-processing and much more. There are four different rendering paths that can be used; ‘Forward Rendering’, ‘Deferred Shading’, ‘Legacy Deferred 'and ‘Legacy Vertex Lit’.
For all test I used the URP (Universal Render Pipeline) that comes with the Viking scene. This URP uses Forward Rendering.
As stated in[Unity's Documentation]((https://docs.unity3d.com/Manual/RenderingPaths.html)) about Forward Rendering: “Real-time lights are very expensive to render in forward rendering. To offset this cost, you can choose how many lights Unity should render per-pixel at any one time. Unity renders the rest of the lights in the Scene at lower fidelity: per-vertex, or per-object.”
When I setup the tests, I kept the settings the way they were. As for the lighting, it renders the main and additional lights per pixel. This means that the lighting will be heavy to calculate. The results from the realtime lighting tests in the editor confirms that.

The average FPS results from the tests with baked Occlusion Culling (diagram 1, figure 10) are surprisingly almost the same or lower than the results from the tests with no Occlusion Culling. This can be due to the fact that Occlusion Culling not always increases performance. This depends on the specifications of the hardware of the computer.

When looking at the average triangle count (diagram 2, figure 10), baked Occlusion Culling helps decreasing the average triangle count. In this case around 4,76%. If we compare the average triangle amount results from test 2 with the results of test 1, we see that test 2 has a higher amount then test 1. This is because with forward rendering lighting, each light causes each object it affects to be rendered again for that light. As stated in [this](https://forum.unity.com/threads/why-does-light-add-verts-and-tris.291872/) Unity Forum post. In test 1 we also had Forward Rendering, but that lighting was baked. In test 2 the lighting is calculated during runtime. That's why the triangle count in test 2 is more then test 1.


### Results hypothesis
My hypothesis was almost right. The build of the FPS is higher than the ones from the editor. My prediction that the FPS will be below 100 only applies to the results from the editor. So that one was 50% true. The average FPS results from the tests with baked Occlusion Culling are almost the same as the ones without. So with realtime lighting, baked Occlusion Culling doesn’t really improve the FPS in this test setup. My hypotheses about baked Occlusion Culling decreasing the average triangle amount with 5% is almost true. In this case it was 4,76%, but that is close enough to 5%.





***
# Final results
The purpose of this research was to know more about the following topics:
* How much influence (baked) lighting has on the amount of frames per second
* How much influence (baked) lighting has on the amount of rendered triangles
* How much influence (baked) Occlusion Culling has on the amount of frames per second
* How much influence (baked) Occlusion Culling has on the amount of rendered triangles  
 
**How much influence (baked) lighting has on the amount of frames per second**  
Baked lighting has almost no influence on the amount of frames per second. It does has a huge influence in the size of the project/game. The size of the lighting (lightmaps) influences the startup time from a project/game. It takes longer to load, but is more pleasing to the eye then no baked lighting.

**How much influence (baked) lighting has on the amount of rendered triangles**  
(Baked) Lighting has a huge effect on the amount of rendered triangles. When lighting is already baked, the amount of rendered triangles is far lower then realtime lighting. It is always advisable to choose no baked lighting (realtime disabled) or baked lighting over realtime lighting.  
For example; in my tests no baked lighting, original and heavier baked lighting have an average traingle amount of 11.5 million. For realtime lighting that was 23.5 million.  

**How much influence (baked) Occlusion Culling has on the amount of frames per second**  
For everything except realtime lighting, baked Occlusion Culling did improve the amount of frames per second. The value in these test was not a lot higher, only around 5 FPS. But there was an improvement. The usage of baked Occlusion Culling really depends on the hardware of the computer that runs the application/game. Occlusion Culling is more likely to result in performance improvements when a project is GPU-bound (due to overdraw). This is also stated in the [Unity's Documentation](https://docs.unity3d.com/Manual/OcclusionCulling.html) about Occlusion Culling. When a computer runs a game mostly on a CPU, the results will not increase when using Occlusion Culling.  

**How much influence (baked) Occlusion Culling has on the amount of rendered triangles**  
In all tests, baked Occlusion Culling did decrease the amount of rendered triangles. The amount is not very large (around 5%), but it is always helpful. The reason that percentage is not higher, is because Unity also has View Frustum Culling standard enabled. Occlusion Culling then only helps for objects that cover other objects. 

**What could be improved about the test setup?**
The research I did took a lot of time. I also tried to think about as many things as possible that could influence the results. I realize that there are always things that I didn't thought of or didn't know about. So that's why I made a list of things that I could do better next time:  
* Test with different scenes. I only used one scene for all my tests. To get more reliable results I should test with different scenes.
* Run more tests. To take a reliable average I ran every test 5 times. This number could be higher to get more reliable results. The reason I did 5 is because every test takes around 69 second. I had 8 different scenes that I needed to test, so I didn't want to spend a lot of time waiting on results. It now took around 2 times 45 minutes to get the results for the FPS and triangles.
* Create a better test script at the start. For the FPS I wrote a script that only prints the value of a test once. So after every test I needed to drag and drop the file with results somewhere safe and press play again. For the triangles, I wrote a script that runs the amount of times that I say. This is much faster then what I did at the start.
* Test different aspect of Occlusion Culling. I now only tested the standard version of Occlusion Culling, I did not change any settings for testing.
* Measure load(ing) times, this will give an insight in how long it takes to start a game (when testing different sizes of lightmaps).





### Video
I recorded the test setups with no baked lighting. There were two scenes, one with baked Occlusion Culling and one with no baked Occlusion Culling. In the video you can see the visual representation what a scene looks like from a general overview when there is baked and no baked Occlusion Culling.  
The link to the video: [https://youtu.be/-Q9AsPG0Zg0](https://youtu.be/-Q9AsPG0Zg0).





***
# Sources
### Figures
* Figure 1: Opsenica, B. O. (2020, December 24). Frustum Culling. Bruno Opsenica’s Blog. Retrieved March 15, 2022, from [https://bruop.github.io/frustum_culling/](https://bruop.github.io/frustum_culling/)
* Figure 2: Viking Village URP | Tutorial Projects. (2015, February 18). Unity Asset Store. Retrieved March 15, 2022, from [https://assetstore.unity.com/packages/essentials/tutorial-projects/viking-village-urp-29140](https://assetstore.unity.com/packages/essentials/tutorial-projects/viking-village-urp-29140)
* Figure 3: self-made
* Figure 4: self-made
* Figure 5: self-made
* Figure 6: self-made
* Figure 7: self-made
* Figure 8: self-made
* Figure 9: self-made
* Figure 10: self-made

### Articles
* Article 1: Gonakhchyan, V. I. (2020). Occlusion Culling Algorithm Based on Software Visibility Checks. Programming and Computer Software, 46(7), 454–462. [https://doi.org/10.1134/s0361768820070038](https://doi.org/10.1134/s0361768820070038)
***