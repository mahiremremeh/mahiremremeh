## Featured engineering project

### [RainRobust-LiDAR](https://github.com/mahiremremeh/RainRobust-LiDAR)

How much does rain affect a LiDAR detector's ability to locate cars? I explored this question with paired CARLA scans, keeping the scene and vehicle labels fixed while changing the simulated sensor returns.

I trained two compact PointPillars variants on the same training episodes. On 600 held-out scans under heavy synthetic rain, weather-aware training raised vehicle AP3D at IoU 0.5 from **37.24% to 67.79%**.

[Watch the 10-second replay](https://github.com/mahiremremeh/RainRobust-LiDAR/blob/main/results/main/replay.mp4) · [Explore the benchmark](https://github.com/mahiremremeh/RainRobust-LiDAR/blob/main/results/main/BENCHMARK.md) · [Read the technical report](https://github.com/mahiremremeh/RainRobust-LiDAR/blob/main/reports/TECHNICAL_REPORT.md)