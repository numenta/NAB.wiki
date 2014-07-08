Scoring takes into accounts the various needs of a user of an anomaly detection system or product. You must produce timely alerts, not produce too many alerts, and be sensitive to the various weights that a given user puts on missing anomalies vs. getting false alarms.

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

### Anomalous and Transition Periods

![Anomalous and Transition Periods](https://raw.githubusercontent.com/numenta/NAB/master/wiki/images/3%20-%20Anomalous%20and%20Transition%20Periods.png)

### A Complex Case

![A Complex Case](https://raw.githubusercontent.com/numenta/NAB/master/wiki/images/4%20-%20Complex%20Trend%20Case.png)

