# human-activity-recognition-matlab
MATLAB implementation of Human Activity Recognition using smartphone accelerometer data.
Title: Human Activity Recognition Using Smartphone Accelerometer


Introduction:

With the rapid advancement of sensors in mobile devices, smartphones today are equipped with efficient accelerometers that can capture detailed motion data. These sensors open up exciting possibilities for activity recognition in health monitoring, sports analytics, and smart environments. In this experiment, we will utilize the smartphone to record and analyze acceleration data corresponding to different human activities, such as walking on a flat surface, climbing stairs, and descending stairs.

By processing this data and developing a step detection algorithm, one will gain hands-on experience in working with real-world sensor data and implementing algorithms for activity recognition. Additionally, you will explore practical methods for data collection and transmission using readily available mobile applications and communication methods like Bluetooth.

Basic Theory:

An accelerometer measures the acceleration forces acting on a device. These forces can be static (like gravity) or dynamic (caused by movement). When a person walks or climbs stairs, characteristic patterns appear in the accelerometer data. By analyzing these patterns, it is possible to classify the type of movement and even count the number of steps.
A typical method for step detection involves:

Calculate the magnitude of acceleration using the three-axis data by squaring each acceleration component ,  and , summing them, and then taking the square root of the result. ,  and represent acceleration in ,  and  directions respectively.
Filtering techniques can be applied to smooth the data and remove noise. Low-pass filtering is commonly applied to remove high-frequency noise that comes from jitter, certain sensor imperfections, or small vibrations not related to actual human motion. A Simple Moving Average (SMA) Filter is an option, where average of a fixed number of past readings is used to smooth out the noise. You may start with a moving average filter because it is simple to implement in Python or any basic programming environment.

Detecting peaks in the filtered signal to count steps.
Using the interval between peaks to filter out noise and false positives.

​Smartphones provide an accessible and versatile platform for such experiments, and applications like “Physics Toolbox Sensor Suite Pro” allow for data logging and easy data export via Bluetooth or other methods.

Cell Phone and App Selection:
We shall use our own smartphones for this experiment. Android devices are preferred as they offer easy access to sensor data.
One of the recommended Apps is Physics Toolbox Sensor Suite Pro. This app allows users to log acceleration data and export it in various formats (CSV, etc.). Data can be transferred to a PC via Bluetooth, email, or cloud services for further processing. You are free to explore other equivalent apps that allow accelerometer data logging and export.

Procedure:
A. Initial Testing of Accelerometer
Install the Physics Toolbox Sensor Suite Pro (or equivalent) app on the smartphone.
Place the phone flat on a table. Record the accelerometer data for a few seconds to confirm the static reading (~9.8 m/s² along the Z-axis, negligible on X and Y axes).
Repeat step-2 by placing the phone at different angles such that the acceleration along each specific axis approaches ~9.8 m/s², while the other axes show near-zero acceleration. This will help in understanding how gravity affects each axis individually and verify the correct functioning of the accelerometer.
Perform simple movements (shake, rotate, etc.) to understand dynamic responses. Record the data.
B. Data Collection During Activities
Place the smartphone securely in your pocket.
Use the app to start recording accelerometer data.
i. Walking on a Flat Surface
Walk at a natural pace on a flat floor for about 20–30 meters.
Stop recording and save the data.
ii. Climbing Up the Stairs
Climb a staircase at a normal pace while recording data.
Stop recording and save the data.
iii. Climbing Down the Stairs
Descend the staircase while recording data.
Save the recorded data.
Transfer the data to a PC using Bluetooth, email, or cloud services.
Data Analysis and Algorithm Development:

-Import the data into a suitable analysis environment (Python, MATLAB, Excel, etc.).

-Compute the magnitude of acceleration from the X, Y, and Z axis data.

-Apply a smoothing filter (moving average, for example).

-Implement a peak detection algorithm to identify steps:

Define a threshold based on observed data.
Ensure time intervals between peaks are within the expected walking or climbing cadence.
-Classify the activity:

Compare the frequency and pattern of peaks for walking vs. stair climbing.
Develop logic in your program to differentiate between activities based on observed patterns.
Extend the program to count steps and display the activity detected in real-time (optional, for advanced students).


Report:
Your report should include the following:

Objective
Briefly state the goal of the experiment.
Description of Tools Used
Phone model, specifications of the accelerometer, sampling rate selected,  app selected, method of data transfer.
Initial Accelerometer Testing Results
Static and dynamic response observations.
Data Collection Summary
Number of data points, duration, activities performed.
Algorithm Description
Steps in preprocessing, peak detection, and activity classification.
Results
Plots of raw and processed accelerometer data for important activities.
Step count results for each activity.
Activity classification outcomes.
Discussion
Accuracy of the step count and activity recognition.
Challenges faced and suggestions for improvement.
Conclusion
Summarize findings and insights from the experiment.
Note:

In addition to the report, a live online demonstration will be scheduled as part of the evaluation to assess the completion of the experiment.

