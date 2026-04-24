# Loneliness and well-being in Finnish immigrants: A multimodal dataset from wearables and passive data collection

## Overview

The dataset consists of longitudinal physiological, behavioral, and self-reported data collected from first-generation immigrants in Finland during 2022 and 2023. The study included 39 participants aged 18–65, all fluent in English and experiencing loneliness (UCLA Loneliness Scale score ≥28). Data were collected over a 28-day period using multimodal sources, including the Samsung Watch Active 2, Oura Ring, and the AWARE smartphone application.

The dataset includes raw and processed data on cardiovascular health, sleep patterns, physical activity, smartphone usage, and mental health assessments. Daily and weekly ecological momentary assessments (EMA) captured momentary emotional states, while structured surveys administered through Centralive provided insights into participants' mental health and well-being.

## Data and File Structure

At the root of the dataset directory, each participant has an individual folder, named "Participant_x," where "x" represents a unique participant identifier. These folders contain all data collected from that participant, organized into four subfolders based on data sources:

* **Aware**: Passive smartphone usage data collected through the AWARE app.
* **Oura**: Sleep and activity data collected from the Oura Ring.
* **Watch**: Physiological and motion data from the Samsung Watch Active 2.
* **Survey**: Self-reported mental health and well-being assessments.

Each subfolder contains Comma-Separated Value (CSV) files with relevant data points. A description of the variables in each file is provided below.

### Data Gaps and Exceptions

* **Phone permissions**: Specific power-management settings prevented continuous background recording.
* **Device power-saving modes**: Under real-life usage, the wearables sometimes entered a low-power state, interrupting scheduled data captures.
* **Participant choice**: Participants were informed they could remove the device if it interfered with normal activities; in some cases, they chose not to wear it consistently.

Due to phone permission settings, real-world device power-saving modes, or participant choice not to wear the device, certain expected data are missing.

* **Participant 25 (Oura)**

  Participant 25’s Oura device was never connected, so no Oura data exist for this participant. The Oura subfolder for Participant_25 remains empty.
* **Watch 12-Minute PPG Segments (Participants 14, 24, 46)**

  The  12-minute PPG segment every two hours for Participants 14, 24, and 46 are not available in the dataset.

### 1. Aware (Smartphone Data)

This folder contains passive smartphone usage and behavioral data collected using the AWARE app. Data files include:

* **battery.csv**: Logs on battery usage and charging events.
* **calls.csv**: Records of incoming and outgoing calls.
* **messages.csv**: Logs of sent and received text messages.
* **notifications.csv**: Information on received notifications.
* **screen.csv**: Data on screen usage, such as screen-on and screen-off events.

#### Table 1. Variables in battery.csv

| Column Name            | Description                                        | Type                     |
| ---------------------- | -------------------------------------------------- | ------------------------ |
| timestamp              | 13-digit timestamp                                 | Timestamp (milliseconds) |
| participant            | Participant ID                                     | String                   |
| battery\_charge\_start | Percentage of the battery when starting to charge  | Integer                  |
| battery\_charge\_end   | Percentage of the battery when stopping the charge | Integer                  |

#### Table 2. Variables in calls.csv

| Column Name | Description                                                                                                      | Type                     |
| ----------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------ |
| timestamp   | 13-digit timestamp                                                                                               | Timestamp (milliseconds) |
| participant | Participant ID                                                                                                   | String                   |
| dur         | Length of the call session                                                                                       | Integer                  |
| type        | Android: 1 – incoming, 2 – outgoing, 3 – missed; iOS: 1 – incoming, 2 – connected, 3 – dialing, 4 – disconnected | Integer                  |

<br />

#### Table 3. Variables in messages.csv

| Column Name   | Description            | Type                     |
| ------------- | ---------------------- | ------------------------ |
| timestamp     | 13-digit timestamp     | Timestamp (milliseconds) |
| participant   | Participant ID         | String                   |
| message\_type | 1 – received, 2 – sent | Integer                  |

#### Table 4. Variables in notifications.csv

| Column Name       | Description                                 | Type                     |
| ----------------- | ------------------------------------------- | ------------------------ |
| timestamp         | 13-digit timestamp                          | Timestamp (milliseconds) |
| participant       | Participant ID                              | String                   |
| package\_category | Application’s category in Google Play Store | String                   |

#### Table 5. Variables in screen.csv

| Column Name    | Description                       | Type                     |
| -------------- | --------------------------------- | ------------------------ |
| timestamp      | 13-digit timestamp                | Timestamp (milliseconds) |
| participant    | Participant ID                    | String                   |
| screen\_status | 0=off, 1=on, 2=locked, 3=unlocked | Integer                  |

### 2. Oura (Sleep and Activity Data)

This folder holds data collected from the Oura Ring, covering metrics related to sleep and physical activity. The dataset has been aligned by timestamp to ensure consistency across features.

* Variables with "sleep_5min" in their names were sampled every five minutes while participants were asleep.
* Variables with "activity_5min" were recorded every five minutes throughout the day.
* Variables with "1min" were recorded every one minute throughout the day.
* All other features were recorded once per day.

For variable descriptions, refer to the Oura API Documentation (Oura Ring Cloud API, v2).

#### Table 6. Variables in oura.csv

| Column Name                                    | Description                                                                                                                          | Type (Unit)              |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------ |
| timestamp                                      | 13-digit timestamp                                                                                                                   | Timestamp (milliseconds) |
| participant                                    | Participant ID                                                                                                                       | String                   |
| OURA\_activity\_average\_met                   | Average metabolic equivalent of task (MET), indicating the average activity intensity.                                               | Float (calories)         |
| OURA\_activity\_cal\_active                    | Total calories burned during active periods.                                                                                         | Integer                  |
| OURA\_activity\_cal\_total                     | Total calories burned                                                                                                                | Integer                  |
| OURA\_activity\_class\_5min                    | Activity classification data every 5 minutes. (0=non wear, 1= rest, 2= inactive, 3=low activity, 4=medium activity, 5=high activity) | Integer                  |
| OURA\_activity\_daily\_movement                | Daily total movement, usually measured in steps or distance traveled.                                                                | Integer                  |
| OURA\_activity\_high                           | Total time spent in high-intensity activity, measured in minutes.                                                                    | Integer                  |
| OURA\_activity\_inactive                       | Total inactive time, measured in minutes.                                                                                            | Integer                  |
| OURA\_activity\_inactivity\_alerts             | Number of inactivity alerts triggered after prolonged inactivity.                                                                    | Integer                  |
| OURA\_activity\_low                            | Total time spent in low-intensity activity, measured in minutes.                                                                     | Integer                  |
| OURA\_activity\_medium                         | Total time spent in medium-intensity activity, measured in minutes.                                                                  | Integer                  |
| OURA\_activity\_met\_1min                      | Per-minute MET data.                                                                                                                 | Float                    |
| OURA\_activity\_met\_min\_high                 | Total MET minutes for high-intensity activity.                                                                                       | Integer                  |
| OURA\_activity\_met\_min\_inactive             | Total MET minutes for inactivity.                                                                                                    | Integer                  |
| OURA\_activity\_met\_min\_low                  | Total MET minutes for low-intensity activity.                                                                                        | Integer                  |
| OURA\_activity\_met\_min\_medium               | Total MET minutes for medium-intensity activity.                                                                                     | Integer                  |
| OURA\_activity\_non\_wear                      | Total time when the device was not worn, measured in minutes.                                                                        | Integer                  |
| OURA\_activity\_rest                           | Total time at rest, measured in minutes.                                                                                             | Integer                  |
| OURA\_activity\_rest\_mode\_state              | Rest mode state, indicating whether the user was in rest mode.                                                                       | Boolean                  |
| OURA\_activity\_score                          | Activity score, assessing overall daily activity level.                                                                              | Integer                  |
| OURA\_activity\_score\_meet\_daily\_targets    | Score for meeting daily targets, evaluating if daily activity goals were achieved.                                                   | Integer                  |
| OURA\_activity\_score\_move\_every\_hour       | Score for moving every hour, evaluating if the user had activity each hour.                                                          | Integer                  |
| OURA\_activity\_score\_recovery\_time          | Recovery time score, assessing user’s recovery status.                                                                               | Integer                  |
| OURA\_activity\_score\_stay\_active            | Stay active score, evaluating user’s consistent activity levels.                                                                     | Integer                  |
| OURA\_activity\_score\_training\_frequency     | Training frequency score, evaluating the user’s training frequency.                                                                  | Integer                  |
| OURA\_activity\_score\_training\_volume        | Training volume score, assessing the overall volume of user’s training.                                                              | Integer                  |
| OURA\_activity\_steps                          | Total steps, indicating the daily number of steps taken.                                                                             | Integer                  |
| OURA\_activity\_target\_calories               | Target calories, user-defined goal for daily calorie burn.                                                                           | Integer                  |
| OURA\_activity\_target\_km                     | Target distance in kilometers, user-defined goal for daily walking or running distance.                                              | Float                    |
| OURA\_activity\_target\_miles                  | Target distance in miles, user-defined goal for daily walking or running distance.                                                   | Float                    |
| OURA\_activity\_to\_target\_km                 | Remaining distance to target in kilometers, indicating how much distance is left to reach the target.                                | Float                    |
| OURA\_activity\_to\_target\_miles              | Remaining distance to target in miles, indicating how much distance is left to reach the target.                                     | Float                    |
| OURA\_activity\_total                          | Total active time, measured in minutes.                                                                                              | Integer                  |
| OURA\_ideal\_bedtime\_bedtime\_window\_end     | End time of the ideal bedtime window.                                                                                                | Timestamp                |
| OURA\_ideal\_bedtime\_bedtime\_window\_start   | Start time of the ideal bedtime window.                                                                                              | Timestamp                |
| OURA\_readiness\_period\_id                    | Unique identifier for the readiness period.                                                                                          | String                   |
| OURA\_readiness\_rest\_mode\_state             | Readiness rest mode state, indicating whether the user was in rest mode.                                                             | Boolean                  |
| OURA\_readiness\_score                         | Readiness score, assessing the user’s overall recovery and readiness state.                                                          | Integer                  |
| OURA\_readiness\_score\_activity\_balance      | Activity balance score, assessing balance between activity and rest.                                                                 | Integer                  |
| OURA\_readiness\_score\_hrv\_balance           | HRV balance score, assessing balance in heart rate variability.                                                                      | Integer                  |
| OURA\_readiness\_score\_previous\_day          | Previous day’s readiness score.                                                                                                      | Integer                  |
| OURA\_readiness\_score\_previous\_night        | Previous night’s readiness score.                                                                                                    | Integer                  |
| OURA\_readiness\_score\_recovery\_index        | Recovery index score, assessing user’s recovery speed.                                                                               | Integer                  |
| OURA\_readiness\_score\_resting\_hr            | Resting heart rate score, assessing resting heart rate health.                                                                       | Integer                  |
| OURA\_readiness\_score\_sleep\_balance         | Sleep balance score, assessing sleep quality and balance.                                                                            | Integer                  |
| OURA\_readiness\_score\_temperature            | Temperature score, assessing stability and health of temperature.                                                                    | Integer                  |
| OURA\_sleep\_average\_breath\_variation        | Average breathing rate variation, assessing variation in breathing rate.                                                             | Float                    |
| OURA\_sleep\_awake                             | Total awake time during sleep, measured in minutes.                                                                                  | Integer                  |
| OURA\_sleep\_bedtime\_end\_delta               | Difference between actual and planned wake-up time, measured in minutes.                                                             | Integer                  |
| OURA\_sleep\_bedtime\_start\_delta             | Difference between actual and planned bedtime, measured in minutes.                                                                  | Integer                  |
| OURA\_sleep\_breath\_average                   | Average breathing rate, measured in breaths per minute.                                                                              | Float                    |
| OURA\_sleep\_deep                              | Time spent in deep sleep, measured in minutes.                                                                                       | Integer                  |
| OURA\_sleep\_duration                          | Total sleep duration, measured in minutes.                                                                                           | Integer                  |
| OURA\_sleep\_efficiency                        | Sleep efficiency, ratio of total sleep time to time in bed.                                                                          | Integer                  |
| OURA\_sleep\_got\_up\_count                    | Number of times user got up during sleep.                                                                                            | Integer                  |
| OURA\_sleep\_hr\_5min                          | Heart rate data every 5 minutes during sleep.                                                                                        | Integer                  |
| OURA\_sleep\_hr\_average                       | Average heart rate during sleep.                                                                                                     | Integer                  |
| OURA\_sleep\_hr\_lowest                        | Lowest heart rate during sleep.                                                                                                      | Integer                  |
| OURA\_sleep\_hypnogram\_5min                   | Sleep stage data every 5 minutes. (1=Deep Sleep, 2=Light Sleep, 3=REM Sleep, 4=Awake)                                                | String                   |
| OURA\_sleep\_is\_longest                       | Indicates if the sleep period was the longest sleep session of the day.                                                              | Boolean                  |
| OURA\_sleep\_light                             | Time spent in light sleep, measured in minutes.                                                                                      | Integer                  |
| OURA\_sleep\_lowest\_heart\_rate\_time\_offset | Offset time to the lowest heart rate during sleep, measured in minutes.                                                              | Integer                  |
| OURA\_sleep\_midpoint\_at\_delta               | Offset between actual and planned sleep midpoint, measured in minutes.                                                               | Integer                  |
| OURA\_sleep\_midpoint\_time                    | Midpoint time of the sleep period.                                                                                                   | Timestamp                |
| OURA\_sleep\_onset\_latency                    | Sleep latency, time taken to fall asleep, measured in minutes.                                                                       | Integer                  |
| OURA\_sleep\_period\_id                        | Unique identifier for the sleep period.                                                                                              | String                   |
| OURA\_sleep\_rem                               | REM sleep duration, measured in minutes.                                                                                             | Integer                  |
| OURA\_sleep\_restless                          | Restless time during sleep, indicating periods of disturbance.                                                                       | Integer                  |
| OURA\_sleep\_rmssd                             | RMSSD value during sleep, assessing heart rate variability.                                                                          | Float                    |
| OURA\_sleep\_rmssd\_5min                       | RMSSD data every 5 minutes during sleep.                                                                                             | Float                    |
| OURA\_sleep\_score                             | Sleep score, assessing overall sleep quality.                                                                                        | Integer                  |
| OURA\_sleep\_score\_alignment                  | Sleep alignment score, assessing alignment of sleep time with ideal time.                                                            | Integer                  |
| OURA\_sleep\_score\_deep                       | Deep sleep score, assessing quality of deep sleep.                                                                                   | Integer                  |
| OURA\_sleep\_score\_disturbances               | Disturbance score, assessing interruptions in sleep.                                                                                 | Integer                  |
| OURA\_sleep\_score\_efficiency                 | Efficiency score, assessing effectiveness of sleep duration.                                                                         | Integer                  |
| OURA\_sleep\_score\_latency                    | Latency score, assessing time taken to fall asleep.                                                                                  | Integer                  |
| OURA\_sleep\_score\_rem                        | REM sleep score, assessing quality of REM sleep.                                                                                     | Integer                  |
| OURA\_sleep\_score\_total                      | Total sleep score, assessing overall sleep quality.                                                                                  | Integer                  |
| OURA\_sleep\_temperature\_delta                | Change in body temperature during sleep, measured in degrees Celsius.                                                                | Float                    |
| OURA\_sleep\_temperature\_deviation            | Temperature deviation during sleep, indicating deviation from normal body temperature.                                               | Float                    |
| OURA\_sleep\_temperature\_trend\_deviation     | Temperature trend deviation, indicating trend deviation over time.                                                                   | Float                    |
| OURA\_sleep\_total                             | Total time spent in sleep, measured in minutes.                                                                                      | Integer                  |
| OURA\_sleep\_wake\_up\_count                   | Number of times user woke up during sleep.                                                                                           | Integer                  |

### 3. Watch (Physiological and Motion Data)

This folder contains raw physiological and motion data from the Samsung Watch Active 2. The device generated two types of PPG files:

* **30-second PPG files** (automatically recorded when the Watch detected a sleep event)
* **Scheduled 12-minute PPG segments** (intended to record continuous PPG every two hours; see “Data Gaps and Exceptions” for missing intervals)

Each of these CSV files includes the following columns (sensor streams):

* **PPG** (Photoplethysmogram)
* **Heart Rate (HRM)**
* **Accelerometer (accx, accy, accz)**
* **Gyroscope (gyrx, gyry, gyrz)**
* **Gravity Sensor (grax, gray, graz)**
* **Barometric Pressure Sensor**

#### Table 7. Variables in Watch Data

| Column Name | Description                         | Type                     |
| ----------- | ----------------------------------- | ------------------------ |
| timestamp   | 13-digit timestamp                  | Timestamp (milliseconds) |
| ppg         | Photoplethysmography signal         | Float                    |
| hrm         | Heart rate measured in BPM          | Integer                  |
| accx        | Acceleration in x-axis              | Float                    |
| accy        | Acceleration in y-axis              | Float                    |
| accz        | Acceleration in z-axis              | Float                    |
| grax        | Gravity component in the x-axis     | Float                    |
| gray        | Gravity component in the y-axis     | Float                    |
| graz        | Gravity component in the z-axis     | Float                    |
| gyrx        | Gyroscope measurement in the x-axis | Float                    |
| gyry        | Gyroscope measurement in the y-axis | Float                    |
| gyrz        | Gyroscope measurement in the z-axis | Float                    |
| pressure    | Atmospheric pressure                | Float                    |

### 4. Survey (Self-Reported Assessments)

This folder contains self-reported survey data, administered at different time points through Centralive app. Surveys include:

* **BDI**: Beck Depression Inventory (beginning and end of study)
* **PHQ-9**: Patient Health Questionnaire-9 (weekly)
* **Perceived Stress Scale**: (beginning, weekly, and end of study)
* **Sense of Coherence Scale**: (beginning and end of study)
* **Social Connectedness Scale**: (beginning and end of study)
* **Twente Engagement with E-health Technologies**: (beginning, weekly, and end of study)
* **UCLA Loneliness Scale**: (end of study)
* **EMA**: Daily ecological momentary assessments capturing feelings of loneliness, connectedness, isolation, and positive/negative emotions (rated on a 0-10 scale).

The full wording and question index of all questionnaires are provided in `Surveys.pdf` for reference.

#### Table 8. Additional Variables in Survey Files (Excluding Raw Scale Scores)

| Column name | Description                                | Type     |
| ----------- | ------------------------------------------ | -------- |
| timestamp   | 13-digit timestamp                         | datetime |
| participant | Participant ID                             | string   |
| date        | year-month-day                             | datetime |
| q#          | The item-level response of the participant | string   |

## Additional Notes

To further protect participant privacy while preserving the relative timing of events, all original 13-digit millisecond timestamps have been uniformly shifted by a randomly selected offset. This “date shifting” approach ensures the order and intervals of events remain exactly the same for each participant, supporting downstream analyses of within-participant temporal features (e.g., inter-event durations, activity bursts).


## Human subjects data

All participants provided written informed consent to share their de-identified data for public research purposes at the time of enrollment. 

To protect participant privacy and minimize the risk of re-identification, we applied the following de-identification procedures:

1. All direct identifiers (e.g., names, contact information, device IDs) were removed.
2. Each participant was assigned a pseudonymous identifier in the format Participant_#.
3. Timestamp fields were randomly shifted to obscure precise timing while preserving temporal patterns essential for analysis.
4. App identifiers were generalized into broader categories (e.g., “social media app”).
5. GPS location data were excluded.
