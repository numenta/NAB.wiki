Scoring takes into accounts the various needs of a user of an anomaly detection system or product. You must produce timely alerts, not produce too many alerts, and be sensitive to the various weights that a given user puts on missing anomalies vs. getting false alarms. Under various [user scenarios](User-Scenarios) the detector with the lowest cost across all datasets in the corpus is the best.

Each detector accumulates penalties as it is scored (Cost). A perfect detector will have 0 Cost for a given dataset. Those costs are defined by a user configurable [Cost Matrix](Cost-Matrix) and Lag and Spam penalties which are a function of the values in the Cost Matrix. (See confusion_matrix.py for the governing equations)

The implementation of these rules exists in confusion_matrix.py. Below you'll find illustrations to help you understand scoring concepts like lag, the allowed window, the suppression window, and the transition window.

### Diagram Description

On each diagram there are several parts. There is a black line representing the ground truth of the example case. The line is broken up into single records, and periods to describe the ground truth.

There is a line that represents the behavior of the example detector. The only output of a given detector are alerts and those are shown with red lines.

Then there are highlight boxes which show periods of time being discussed, for example the maximum time allowed to elapse between when an anomaly occurs and a detector alerts is called the Allowed Window.

Finally there is the example metric line. The shape, more than the values, of this line are meant to represent types of anomalies and their properties over time. Do they look like a brief spike? Or a long trend?

Below each diagram you'll find a small key and to the right of the diagram you'll find labels for the Ground Truth line and how the benchmark code would label each example scenario.

### Basics

![Scoring Basics](https://raw.githubusercontent.com/numenta/NAB/master/wiki/images/1%20-%20Scoring%20Basics.png)

Scenario: Two simple anomalies. One is caught immediately. One is not caught. There is also a False Positive.

On the ground truth line you see that 2. is an anomaly. This is scored as a True positive because the output of the detector is to alert exactly when this anomaly occurred (red line).

You then see that at 3. we're in a period of normal behavior according to the Ground Truth line. The detector however has alerted at B. This is scored as a False Positive.

Finally you see at 4. there is another anomaly, however a long period of time (in this case 2 hours) elapses without the detector raising an alert. The detector has failed and this is scored as a False Negative. Note that the 2 hour window is a user preference and in the benchmark a detector is required to be able to adapt to user preferences. See [User Scenarios](User-Scenarios) for more.

### Suppression and Lag

![Suppression and Lag](https://raw.githubusercontent.com/numenta/NAB/master/wiki/images/2%20-%20Suppression%20and%20Lag.png)

Scenario: The same metric data as the previous example with different Detector behavior.

Here we introduce the concepts of a Suppression Period and a Lag Penalty. Users of anomaly detection systems can only handle so many alerts. In fact, generating alerts to rapidly, can cause them to turn off pages, filter email, and miss important system errors. The Suppression Period is a user preference that says, after sending me an alert, how long should a detector wait before sending another? Put another way, what is the maximum frequency a detection system should alert a user? 

In this scenario the user has selected to not get more than 1 alert every 2 hours. All detectors in the benchmark are required to adapt to this user preference. The detector here however has not just sent an alert at A. (a True Positive) but has persisted in sending alerts at B and C. These are unwanted, repetitive alerts and thus "Spam." There is a penalty for spam. It is equivalent to the penalty for one False Positive. Because it should be straight forward for a given detector to be updated to take this user preference into account, we only apply the penalty once per Suppression Period.

Then at 4. we see another anomaly, however here the detector does not output an alert until D. This is less than optimal and so a small Lag Penalty is applied for every record the alert is late. The Lag penalty will never be greater than 1/2 of the cost of False Negative and, if the alert falls outside of the Allowed Window, the Lag Penalty will not be applied, only the full False Negative cost.

### Anomalous and Transition Periods

![Anomalous and Transition Periods](https://raw.githubusercontent.com/numenta/NAB/master/wiki/images/3%20-%20Anomalous%20and%20Transition%20Periods.png)

Scenario: A period of records is collectively considered anomalous. Following this period however a new normal behavior for the metric is encountered. Finally there is a return to the previous normal.

Here we are adding in the concept of Transition Periods. This is period of ambiguity defined by a user preference related to the desired learning rate of a detector. 

3. is a 2 hour window that a user has defined as acceptably ambiguous. All detectors dealing with time-series data need a certain amount of time to determine if a system is still in an anomalous state or has transitioned into a new normal period. During this period we relax the rules on False Positives. A user has acknowledged that this period is ambiguous so we do not penalize alerts during this period. The exception is if this period overlaps with a suppression period. Spam is always penalized.

At 5. We see there is a return to a previously known normal, however as a New Normal had been established an optimal detector should still alert a user on this transition. Here the detector has and it is scored as a True Positive. There is no transition window during 6. because the old normal is known.

### A Complex Case

![A Complex Case](https://raw.githubusercontent.com/numenta/NAB/master/wiki/images/4%20-%20Complex%20Trend%20Case.png)

Scenario: A metric is drifting out of the normal range for an extended period of time.

Here we note that the Ground Truth of this anomaly begins at the start of 2. The Detector catches it after some time and incurs a small lag penalty, but not a False Negative penalty.

After the user has been alerted once, the detector waits until the user defined Suppression Period has ended and then, because the anomaly is on-going, and a new normal has not established itself, alerts again. An ideal detector continues to alert a user if the anomaly is not dealt with.

While it might be argued that a constant trend can be "normal" 1. in most real world cases it is a symptom of an ongoing problem and 2. no "normal" trends appear in the corpus. When we have encountered systems with normal trend behavior, it is almost always the case that this is displayed to an end user as a graph of the metric _delta_ over time. All metrics in the corpus are absolute value as opposed to deltas.