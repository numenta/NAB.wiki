A User Scenario is a set of preferences that an end user at a representative company might require of an ideal detection system.

NAB has 4 User Scenarios which are defined in user-scenarios.yaml.

#### Components

* Cost Matrix
    * The costs (penalties) associated with error types.
* Scoring Window
    * Minutes
    * The time period for the Allowed Window, Suppression Window, and Transition Window

#### Example

User A works at a SaaS company in the operations department. She has thousands of metrics to monitor and uses a given detector to provide alerts across all of them. The system she works with is fairly robust and so she only wants to be alerted to anomalies a detector is very sure are out of the ordinary. She does not want to have to deal with a lot of False Positives. She wants to know about important anomalies as soon as possible and when alerted she usually can resolve them in less than an hour. 

Cost Matrix

False Positive Penalty: 100

False Negative Penalty: 50

Scoring Window: 30 minutes

A detector under this scenario will be scored well if it produces very few False Positives, and when it alerts it alerts quickly following the onset of an anomaly (Allowed Window). If it alerts again after 30 minutes (Suppression window) that's fine as she expects to have fixed the problem by then.