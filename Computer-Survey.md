| Link | Dimensions | Mass | Power | Storage | Performance |
|-|-|-|-|-|-|

## Seconds per Inference (y-axis):
- Represents the time it takes for the system to complete a single prediction or a decision based on a trained machine learning model. 
- A lower value is preferred because it indicates that the system can make faster predictions or decisions.

## Operations per Second (Ops/sec) (x-axis):
- Represents the computational capability or the throughput of the system.
- Specifically, it indicates how many operations (e.g., mathematical calculations) the system can handle in one second.
- A higher value means that the system is more powerful and can handle more operations in less time.

## Meeting Deadlines
The critical insight comes from the deadlines and the intersection with the deadlines. Deadlines represent the time available before the satellite moves to the next frame's worth of ground distance.

1. If the seconds per inference 
- is consistently below the deadline for a given focal length, it means the system can process images in real-time or faster without lagging.
- exceeds the deadline before intersecting, it indicates a potential lag in processing, resulting in missed frames or data loss.

2. As the pixel size increases, the operations required per inference generally increase. This implies that images with larger pixel sizes demand more computational power to process.

3. Different focal lengths will have different Ground Sample Distances (gsd) and therefore different deadlines:
- A smaller focal length would result in a larger GSD, meaning the satellite covers more ground per frame, potentially reducing the deadline time.
- A larger focal length would yield a finer resolution but at the cost of covering less ground per frame, potentially increasing the deadline time.

![Ops_vs_Inference_@1 40e-06_ops_8 80e+09](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/97814993/fde4352e-834b-4770-b208-89cd46aa3504)
![Ops_vs_Inference_@1 76e-06_ops_8 20e+10](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/97814993/fbbc4675-56a4-4822-80e4-2e25766cd009)
![Ops_vs_Inference_@2 12e-06_ops_2 96e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/97814993/ae395026-99d8-41c9-bfe1-e1139a83712b)
![Ops_vs_Inference_@2 48e-06_ops_3 16e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/97814993/b8a8cfc4-2916-42ee-96d9-ff4812607d1d)
![Ops_vs_Inference_@2 84e-06_ops_3 86e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/97814993/ebc41a33-a323-400d-b2a7-850e0c90cc6e)
![Ops_vs_Inference_@3 20e-06_ops_4 34e+11](https://github.com/cmu-spacecraft-design-build-fly-2023/documentation/assets/97814993/5a226def-9882-45cc-8be0-fdeff52481c4)
[3D Interactive Plot](https://colab.research.google.com/drive/1dYBfn46F_N_2GpIEMuy9g8GjoFb23D5T?usp=sharing)

