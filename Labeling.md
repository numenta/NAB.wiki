This document was provided to labelers of datasets for which details of the underlying causes were not known. Only those periods which were agreed upon by multiple labelers as anomalous were labeled anomalous. Periods of disagreement between labelers were labeled as ambiguous. Datasets for which there was no agreement were discarded and do not appear in the corpus.

### Definition

An anomaly is something which deviates from normal behavior.

### Guidelines

The nature of this task involves ambiguity. When in doubt use your best judgement.

#### Setup

You must have gef and plotly installed.

Begin by opening one unlabeled dataset csv in Excel or OpenOffice and save as a copy with your name appended to the csv file name in your folder under labeledData.

e.g. unlabeledData/spikey_dataset.csv -> labeledData/john/spikey_dataset_john.csv 

In addition, view that dataset by using the gef view tool.

    gef view unlabeledData/dataset.csv

Visually inspect the data using both tools while following the guides below. Record labels in the csv file and save frequently.

#### Probationary Period

Do not label any anomalies within the first 600 records of the dataset. These will not be scored. These records should all have the label 0.5 (ambiguous).

#### Dataset Body

Begin scoring after the probationary period.

For any record or period of records that you feel is anomalous in the dataset mark that record or series of records with a 1.0 (anomalous) in the 'label' column of the csv file.

All other records should be labeled 0.0 (normal).

At the point where a New Normal is established that record should be marked in the "notes" column with "TPB" (transition period begins). The label column should be 0.0. That point will be used during scoring, in combination with a user-profile specific time window, to define how quickly a detector should learn a new normal regime.

#### Value anomalies

A value which is distinct from all previously seen values is anomalous. 

A value is distinct when it is reasonably different from close values.

##### Examples

If previously seen values fall between 30.0 and 60.0 and there is a value of 70.0 that would be distinct.

If previously seen values fall between 30.0 and 35.0 and 60.0 and 65.0 a value of 40.0 would be distinct.

If previously seen values fall between 0.01000 and 0.01005 and you see a value of 0.011 that would be distinct.

#### Pattern anomalies

If there is a change in an established pattern of values that change is anomalous.

##### Examples

If there is a regular appearance of two spikes in value together and there is an unprecedented appearance of four spikes together that is anomalous.

If there is a regular appearance of a spike at the same time every day and that spike changes in value (even to a value which has been seen previously in another context) that is anomalous.

If there is a regular appearance of a spike at the same time every hour and a spike fails to appear at the expected time that is anomalous.

#### Composite anomalies

Combinations of value and pattern anomalies are anomalous. 

Small changes over time which sum to either a pattern or value anomaly are anomalous.

##### Examples

If a steady value begins to drift, such that no individual value is truly distinct from past values, but over time there is an obvious trend, the entire period of drift is anomalous.

If an established pattern such as spikes with a regular interval begins to drift (the interval lengthens slowly) the entire period of drift is anomalous.

#### New Normals

If values enter a new, consistent range a new normal has been established.

If a pattern changes into a new steady pattern a new normal has been established.

The beginning of a new normal regime should be marked in the "notes" column with "TPB" (transition period begins).

##### Examples

All previous values vary between 10.0 and 11.0 and then after **one record** begin varying between 15.0 and 16.0 continues that way for the rest of the dataset. As per Value Anomalies the transition is an anomaly. After some period of time the new regime is the new normal. 

All previous values vary between 20.0 and 40.0 and then after **a period of chaotic behavior** begin varying between 8.0 and 9.0. As per Value Anomalies the transition **period** is an anomalous. After some period of time the new regime is the new normal. 

A pattern of three spikes every hour transitions to a pattern of two spikes every hour and continues in that fashion for the rest of the dataset. After the **second appearance** of the new pattern the new pattern is the new normal.