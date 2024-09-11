In order for a material to not obscure the player, one can create the following graph in their material which takes a Vector2 with _start_ and _end_ variables respectively on distance (in centimeters).
![image](https://github.com/user-attachments/assets/138fd3e5-8ea7-4afe-981e-f602c9341f73)

On the main graph, you can then multiple your existing Opacity mask (if any) with this new value. In the below example, there's also some temporal dithering for smoothness.
![image](https://github.com/user-attachments/assets/1177bdb4-e7d4-4fd3-a196-6ba54f158f5f)

Reference: [Foliage Camera Fade - UE4 Materials 101 - Episode 35 (by Ben Cloward)](https://www.youtube.com/watch?v=Lb-SVAPlzfk)