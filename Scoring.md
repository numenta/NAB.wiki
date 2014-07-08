Scoring takes into accounts the various needs of a user of an anomaly detection system or product. You must produce timely alerts, not produce too many alerts, and be sensitive to the various weights that a given user puts on missing anomalies vs. getting false alarms.

The implementation of these rules exists in confusion_matrix.py. Below you'll find illustrations to help you understand scoring concepts like lag, the allowed window, the suppression window, and the transition window.

