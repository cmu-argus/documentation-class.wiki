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
![plot_3 20e-06](https://github.com/cmu-spacecraft-design-build-fly-2023/vision/blob/main/configs.png)
![3D Interactive Plot](https://colab.research.google.com/drive/1dYBfn46F_N_2GpIEMuy9g8GjoFb23D5T?usp=sharing)

## Analysis
- Pixel Size: With an increase in pixel size (while keeping other factors constant), the GSD will increase. This means that the spatial resolution will be coarser.
- Focal Length: Higher focal lengths (other factors kept constant) will result in a smaller GSD, indicating better spatial resolution. This is because the focal length is in the denominator of the GSD formula.
- Altitude: As altitude increases (keeping other factors constant), GSD will increase, resulting in a coarser spatial resolution. This makes sense since the higher you are, the larger the area each pixel will cover.
