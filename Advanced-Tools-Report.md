# Introduction
This report was made for the Advanced Tools course in Saxion CMGT. It focuses on collision detection in the game engine Unity, which is my chosen Tool/Technique/Technology (TTT) for this assignment. This document provides an overview of my project, detailing my contributions to it, and the different testing sessions conducted. The purpose of these tests is to gain insights into how Unity's collision system performs under different conditions and to explore its limitations in terms of performance and accuracy.

# Chosen TTT
I chose collision detection because it is an important part of game physics, allowing objects to interact with each other realistically and meaningfully. As explained by Yang (2015), "Collision Detection is everywhere in computer games: between characters and the environment" (p. 1). Since I often find myself concerned about the performance impact of collisions and physics in my games, I wanted to explore their limitations in Unity. By understanding these constraints I can confidently develop games in the future without worrying about optimization.

# Prototype
The prototype I made to test Unity's physics system includes prefabs with varying parameters such as collider types and physics materials. These prefabs are spawned dynamically through a script which the user has full control of. This spawner also has a seed system to ensure consistency between test sessions. A custom UI is integrated with a test sequence script, allowing for quick experimentation with different object counts and workloads within a fixed time frame. Frame rate is tracked during each test run by a dedicated script that works alongside the test manager. After a test sequence has been completed, the frame-by-frame performance data is recorded to a .csv file, which allows for quick and iterative drawing of graphs.

# Project Progress
I had five major development sessions, each lasting around five hours, in which most of my time was spent setting up the scene in Unity along with other things such as the prefabs and physics materials to easily perform the required testing. To ensure a structured workflow, I used version control throughout the project. My commit history (shown in the image below) reflects the progress I had made throughout the project, including milestones such as the implementation of the testing scripts and the data logging features.

Figure 1: Version control history
### ![Project Progress](https://github.com/user-attachments/assets/6cf8ce44-f9d3-4c58-ac0c-e8c98b851bd6)

# Test 1
### Characteristics
The purpose of test 1 is to test the waters - Keeping the object count low enough to slightly challenge the system, but also not high enough to cause major frame drops. This is why I used a dynamic environment instead of a static one, and also to make the test more representative of real-world gameplay.

Test parameters:
- Object count: 1000
- Object type: Normal (No physics material)
- Environment: Dynamic (Constantly rotating box in which the objects are spawned)
- Test duration: 5 seconds

Figure 2: Test setup (used for both tests):
### ![Test SetupSmall](https://github.com/user-attachments/assets/74449186-2197-4f98-9cca-1b1d9b9e13b1)

### Results
3 Tests were conducted, all with the same parameters except for the object type. A cube, sphere and custom subdivided cube (which uses a convex mesh collider) (fig. 3) were used for each test. The target framerate for the program was also set to 60, which is why the tests' average value is around 60 FPS (Frames Per Second). As you can see in the graph below (fig. 4), the frame rate is mostly the same for each object type, with sudden spikes in performance at some points, due to many collisions happening at once. The positive spikes recorded during the test are most likely a result of Unity "catching up" after a loss in frames. This "catching up" behavior may give the appearance of a brief FPS boost as the engine recalibrates after a high-stress moment. This also happens, because a large amount of objects was simulated in one frame (which causes the lag spike), and in the next frame the system does not have as much memory to process, leading to the aforementioned boost in FPS. This is also why the Mesh Cube has the highest average FPS when compared to the other two object types.

Cube: has the most consistent frame rate, with the least amount of spikes but the spikes that did occur are not small, with the largest one dropping to 38~ FPS at the start of the test.

Cube average FPS: 59,57

Sphere: similar to the cube, but with less intense spikes and a bit more performance overall.

Sphere average FPS: 59,58

Mesh Cube: largest number of spikes consistently occurring throughout the test.

Mesh Cube average FPS: 59,62

Figure 3: Subdivided cube (Mesh Cube) topology:
### ![MeshCube](https://github.com/user-attachments/assets/0f19cf50-42af-43af-bc68-5d3184c39c21)


Figure 4: Frame rate over time for test 1.
### ![Test 1 GraphSmall](https://github.com/user-attachments/assets/d21d24f9-0506-476e-8c31-7f892299c716)

# Test 2

### Characteristics
The purpose of test 2 is to test the limits of the physics system. This is why I increased the object count to 5000 and used a bouncy physics material, it gives me an idea of how far I can push object count and complexity in future projects without severely impacting performance.

Test parameters:
- Object count: 5000
- Object type: Bouncy
- Environment: Dynamic (Constantly rotating box in which the objects are spawned)
- Test duration: 5 seconds

### Results
3 Tests were conducted again, this time with extremely varying results. The frame rate during all of them was so low that the highest amount of frames recorded is 120.

Cube: consistently low, not as varied as the sphere, but also began to stabilize some time after the test has started. Overall much less performance than the sphere, but slightly higher than the mesh cube.

Cube average FPS: 16,41

Sphere: highly varied performance, with a massive spike around 75% into the test. Overall, much higher performance than the cube and mesh cube.

Sphere average FPS: 30,04

Mesh Cube: started off at a low frame rate, but as opposed to the other two object types, it gradually got higher to the point where it would stay mostly consistent.

Mesh Cube average FPS: 15,73

Figure 5: Frame rate over time for test 2.
### ![Test 2 GraphSmall](https://github.com/user-attachments/assets/dafd991d-fa2b-42a6-9e1a-6345bf16ca07)

# Conclusion
Performing these tests and comparing them gave me valuable insight into how the physics system in Unity works, along with what its limits are on a high-end computer. Developing the prototype also taught me a great deal about setting up tests and interpreting data in a clear and concise way. These insights can also guide me when targeting lower-end hardware or mobile devices. Overall, this assignment has largely improved my understanding of physics optimization in Unity, as well as how it processes large amounts of data. Because of this, I feel more confident in making performance-conscious decisions in future projects.

## References
_Yang, F. (2015). Collision detection in computer games (DH2323 Collision Detection I). KTH Royal Institute of Technology. https://www.kth.se/social/files/574684e8f2765458722b5565/DH2323%20Collision%20Detection%20I.pdf_