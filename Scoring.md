Scoring takes into accounts the various needs of a user of an anomaly detection system or product. You must produce timely alerts, not produce too many alerts, and be sensitive to the various weights that a given user puts on missing anomalies vs. getting false alarms.

The implementation of these rules exists in confusion_matrix.py. Below you'll find illustrations to help you understand scoring concepts like lag, the allowed window, the suppression window, and the transition window.

### Basics

![Scoring Basics](https://raw.githubusercontent.com/numenta/NAB/master/wiki/images/1%20-%20Scoring%20Basics.png)

### Suppression and Lag

![Suppression and Lag](https://raw.githubusercontent.com/numenta/NAB/master/wiki/images/2%20-%20Suppression%20and%20Lag.png)

### Anomalous and Transition Periods

![Anomalous and Transition Periods](https://raw.githubusercontent.com/numenta/NAB/master/wiki/images/3%20-%20Anomalous%20and%20Transition%20Periods.png)

### A Complex Case

![A Complex Case](https://raw.githubusercontent.com/numenta/NAB/master/wiki/images/4%20-%20Complex%20Trend%20Case.png)

