This is probably going to be the most tedious step so its recommended you do this step when you have the time to go over this guide fully. 


***
### Shader materials?
> Shader materials is what I use to refer to the material fx files that contain all the preprocessor directives to change how the shader looks. 
![image](https://user-images.githubusercontent.com/46613923/228101416-d7397ac9-a2b3-497e-bde6-f10bd77d0991.png)
![image](https://user-images.githubusercontent.com/46613923/228101451-a67cfe4d-9f4d-44be-bafd-33a8fb7a91c2.png)
### Should I make a new shader material for each material in MMD?
> Short answer: yes. Long answer: As long as your model isn't already split up into different parts. If it doesn't have more than 5 distinctly different pmx materials, yes. 
<br> Each model will have at least 3 different material names. In the case of Dehya, she has 3: `Mat_Hair, Mat_Body, Mat_Face`. Dehya may have 4 Face materials but this is actually a result of the way minmode's pmx script for noesis exports models. Since the face mesh is split into 4 parts but shares the same material. The script will automatically split the material per number of different meshes using the same material.
<br>![image](https://user-images.githubusercontent.com/46613923/228101651-47e45767-08d1-4590-8366-665bbc638c61.png)
<br> Some models may have more than just those kinds. There is also `Mat_Dress` that shows up. There may even more than I know or more that may be added in the future.
<br> The easiest way to create new shader materials for your model is to just simply make a copy and rename it something you will recognize per pmx material. These also all need to stay in the same folder as the original material_default.fx file so it can access the header and the included sub files. 
<br> Going back to one of the previous images. This is the naming convection I use to keep track of the materials. 
<br> ![image](https://user-images.githubusercontent.com/46613923/228101416-d7397ac9-a2b3-497e-bde6-f10bd77d0991.png)

***
### Okay, I've created the needed copies... now what? 
> Next you will copy the rest of the needed textures to your texture folder located in `sub`
(your root shader folder will be different as I'm using my dev version for these screenshots)
<br> These textures are the `_Normalmap`, `_FaceLightmap`, `_SpecularRamp`, & `_MetalMap`
![image](https://user-images.githubusercontent.com/46613923/228103152-fdd9f2dc-a2da-4191-b2ff-3fe67f0fb538.png)

***
### Editing the values in the shader material
> It can be a little intimidating with the amount of values but they're pretty straight forward and not all need to be edited.
<br> This is where the unity materials come in handy. All the shader values correspond to a value in the unity materials files. These are files that can be extracted with the models from the game. Though you may be able to find them online already in a readable format. I won't be providing any files myself. 
<br> 