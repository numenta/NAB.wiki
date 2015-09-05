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

For an algorithm to be used in practice it must run online as data is streaming in, and not in batch. It is necessary the algorithms are computationally efficient to process streaming data, i.e O(N). The following algorithms have been tested on NAB and do not meet this criteria:
- [Lytics Anomalyzer](https://github.com/lytics/anomalyzer)
  - Runs in O(N^2) because for each subsequent record the model retrains over all previous records.
  - The author recommended using the detector within a moving window (250 records) to speed up the algorithm, yielding the following results: 4.42 on the standard profile, 2.39 for rewarding low FP, and 8.58 for rewarding low FN. However this still ran quite slow; e.g. running Anomalyzer on "realKnownCause/machine_temperature_system_failure.csv" took 52m0s, but only 4m39s for the HTM detector.
