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

