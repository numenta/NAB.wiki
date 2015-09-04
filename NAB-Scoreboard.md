# NAB Scoreboards

Higher is better. Scores are normalized 0.0 (Constant detector) to 100.0 (Perfect detector). See the [NAB White Paper](https://github.com/numenta/NAB/wiki#nab-whitepaper) for details on scoring.

| Detector      | Version | Standard Profile | Reward Low FP | Reward Low FN |
|---------------|---------|------------------|---------------|---------------|
| Perfect       | N/A     | 100.0            | 100.0         | 100.0         |
| [Numenta HTM](https://github.com/numenta/nupic)   | 81ec26f | 72.7             | 66.9          | 77.3          |
| [Etsy Skyline](https://github.com/etsy/skyline)  | ???     | 42.3             | 32.1          | 48.6          |
| [Twitter ADVec](https://github.com/twitter/AnomalyDetection) | v1.0    | 40.2             | 36.2          | 43.5          |
| [Twitter ADTs](https://github.com/twitter/AnomalyDetection)  | v1.0    | 33.0             | 27.6          | 36.4          |
| Random        | N/A     | 20.6             | 3.87          | 31.9          |
| Constant      | N/A     | 0.0              | 0.0           | 0.0           |

*As of NAB v0.8*