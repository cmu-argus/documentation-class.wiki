| Link | Interface | Dimensions | Mass | Power | Resolution |
|-|-|-|-|-|-|

## Ground Sample Distance (GSD) Calculation
The GSD for a sensor in a satellite or aerial platform measures the distance between two consecutive pixel centers measured on the ground. In simple terms, GSD represents how big one pixel is on the ground. The lower the GSD, the higher the spatial resolution of the image.

GSD = (pixel size × altitude) / focal length

Where:
- Pixel size is the size of each pixel sensor.
- Altitude is the height from which the image is taken.
- Focal length is the distance between the camera's sensor and its lens.


## Ground Sample Distance (GSD) vs. Altitude Plots

For each pixel size (ranging from 1.40e-06 to 3.20e-06), we computed the GSD values for each combination of focal length and altitude.
A plot is generated where the x-axis represents the altitude (ranging from 400 km to 750 km) and the y-axis represents the GSD values (in m/px).
Various lines represent different focal lengths, and there are reference horizontal lines drawn for specific GSD values like the Okeechobee Limit, Landsat, Dove, and WorldView which represent common or notable standards for remote sensing applications.

![plot_1 40e-06](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/b163baab-df2b-4bc1-b709-5827b9dfab25)
![plot_1 76e-06](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/4a2a5b13-0b5d-47b1-937b-7095d149b265)
![plot_2 12e-06](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/6c4b9cd3-d8f2-4c1d-9c39-36c2db0bedb5)
![plot_2 48e-06](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/fce38ffb-0bd4-4d5c-86e5-527309787e15)
![plot_2 84e-06](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/45603de1-b4f3-4170-ba0c-d5460881a4b8)
![plot_3 20e-06](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/1e892119-a1bd-432c-a948-f19d0af0aad5)
![plot_3 3d](https://github.com/cmu-spacecraft-design-build-fly-2023/vision/blob/main/configs.png)  
[3D Interactive Plot](https://colab.research.google.com/drive/1dYBfn46F_N_2GpIEMuy9g8GjoFb23D5T?usp=sharing)

## Analysis
- Pixel Size: With an increase in pixel size (while keeping other factors constant), the GSD will increase. This means that the spatial resolution will be coarser.
- Focal Length: Higher focal lengths (other factors kept constant) will result in a smaller GSD, indicating better spatial resolution. This is because the focal length is in the denominator of the GSD formula.
- Altitude: As altitude increases (keeping other factors constant), GSD will increase, resulting in a coarser spatial resolution. This makes sense since the higher you are, the larger the area each pixel will cover.


##Operations per second v/s Actual Frame Process Time Plots with varying pixel sizes and operations per frame :

![Ops_vs_Actual_Frame_Process_Time_Pixel_1 40e-06_OpsPerFrame_2 96e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/feb19b1a-1fd0-4561-b266-52e9b5fe2468)
![Ops_vs_Actual_Frame_Process_Time_Pixel_1 40e-06_OpsPerFrame_3 16e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/c3b78026-2551-48c5-a871-43186ae7150d)
![Ops_vs_Actual_Frame_Process_Time_Pixel_1 40e-06_OpsPerFrame_3 86e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/5d64f710-4e55-423d-98bc-cb270200e23b)
![Ops_vs_Actual_Frame_Process_Time_Pixel_1 40e-06_OpsPerFrame_4 32e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/dc343165-8dee-4f30-976d-e6a47eb2460f)
![Ops_vs_Actual_Frame_Process_Time_Pixel_1 40e-06_OpsPerFrame_8 20e+10](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/fcf657d6-a198-4188-bcab-51e14b633136)
![Ops_vs_Actual_Frame_Process_Time_Pixel_1 40e-06_OpsPerFrame_8 80e+09](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/51d7c92e-2631-4219-869d-2b5404d130f6)
![Ops_vs_Actual_Frame_Process_Time_Pixel_1 76e-06_OpsPerFrame_2 96e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/1f01ccbf-876c-47ee-9293-d411723d26c6)
![Ops_vs_Actual_Frame_Process_Time_Pixel_1 76e-06_OpsPerFrame_3 16e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/e19075a8-f10e-45e9-b802-560216925800)
![Ops_vs_Actual_Frame_Process_Time_Pixel_1 76e-06_OpsPerFrame_3 86e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/6d5aaac9-8b0f-42af-ae20-2b7cf276d039)
![Ops_vs_Actual_Frame_Process_Time_Pixel_1 76e-06_OpsPerFrame_4 32e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/0eb49eb8-5136-4c79-a7c3-918a999c1a6b)
![Ops_vs_Actual_Frame_Process_Time_Pixel_1 76e-06_OpsPerFrame_8 20e+10](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/914a0755-c233-49be-82d3-f64aee64b9d9)
![Ops_vs_Actual_Frame_Process_Time_Pixel_1 76e-06_OpsPerFrame_8 80e+09](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/f86adcef-d81a-46d2-bede-0112f235b392)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 12e-06_OpsPerFrame_2 96e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/bd1dbeb8-d4bf-45a4-86a1-7bf5baabe06b)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 12e-06_OpsPerFrame_3 16e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/ee95b81a-7afb-4160-8376-82acf3a03f09)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 12e-06_OpsPerFrame_3 86e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/54963750-898a-4758-98fc-fa26e5cfa549)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 12e-06_OpsPerFrame_4 32e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/f25998bd-494b-4c13-b741-a46b8e8343bd)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 12e-06_OpsPerFrame_8 20e+10](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/75402ec2-81f5-461b-8a1a-89b7e9bfe233)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 12e-06_OpsPerFrame_8 80e+09](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/492a61e6-95ae-4450-8fa0-dac781d5365f)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 48e-06_OpsPerFrame_2 96e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/2699d586-7940-40f5-b042-d9f9449c0c04)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 48e-06_OpsPerFrame_3 16e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/fa05df02-c313-4486-b440-5d2d541fedfe)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 48e-06_OpsPerFrame_3 86e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/c16596f4-99fc-47d4-b942-58b2744077dc)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 48e-06_OpsPerFrame_4 32e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/be754ce9-94dd-444a-8a4b-55b79221151b)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 48e-06_OpsPerFrame_8 20e+10](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/16d4c1d5-7361-4de4-9bb1-08eaf373cd8f)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 48e-06_OpsPerFrame_8 80e+09](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/69015270-ebde-4647-ad03-9be096c8bb5a)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 84e-06_OpsPerFrame_2 96e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/3e139acc-9069-41e7-821e-9b6b256d827a)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 84e-06_OpsPerFrame_3 16e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/3665797b-edae-4da4-a01c-313be17f840e)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 84e-06_OpsPerFrame_3 86e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/745f3ad1-0ec3-4108-9d04-c99190c68a7b)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 84e-06_OpsPerFrame_4 32e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/a891d508-ba98-431e-ae61-f3550c307694)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 84e-06_OpsPerFrame_8 20e+10](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/d1768729-da16-4a29-9695-5b97ab883ec8)
![Ops_vs_Actual_Frame_Process_Time_Pixel_2 84e-06_OpsPerFrame_8 80e+09](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/ae8d70e6-bf5b-41b9-9935-1adef4026847)
![Ops_vs_Actual_Frame_Process_Time_Pixel_3 20e-06_OpsPerFrame_2 96e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/184ed5e7-19f6-41fb-84b5-7d256b185ec6)
![Ops_vs_Actual_Frame_Process_Time_Pixel_3 20e-06_OpsPerFrame_3 16e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/b2b50222-cd97-4a22-9b26-f2e58b44bb98)
![Ops_vs_Actual_Frame_Process_Time_Pixel_3 20e-06_OpsPerFrame_3 86e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/cbfcd778-4657-4f90-a950-ae8074a04da4)
![Ops_vs_Actual_Frame_Process_Time_Pixel_3 20e-06_OpsPerFrame_4 32e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/15665352-dc92-41b1-ac44-aee46b7df0e7)
![Ops_vs_Actual_Frame_Process_Time_Pixel_3 20e-06_OpsPerFrame_8 20e+10](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/c88c1fb7-97a2-4f2c-8c49-64e1ab1ac3e5)
![Ops_vs_Actual_Frame_Process_Time_Pixel_3 20e-06_OpsPerFrame_8 80e+09](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/49280550/78e77069-7d7f-42f8-8f57-d46ff922a766)



