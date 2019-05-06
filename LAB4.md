Welcome to the LAB-2 wiki!

# **Introduction**
***
So far we have learned about connecting different sensors to arduino and displaying data collected from different sensors on an LCD display and posting it on twitter. Then we also learned about interfacing arduino with node-red by connecting an LED light to the arduino through node-red. In this lab we are going to show an End to End system for visualizing sensor data on node red platform by connecting as all the sensors that were previously covered in the class.

# **Objectives**
***
Creating an end to end system to get data from different type of sensor and send that data to node-red to visualize data and then pass the data to twitter in form of tweets. 
1. Connect different type of sensor(temperature,dust,light and etc) with arduino. 
2. Create serial-in node to get data from arduino to node-red. 
3. Create a function node to parse the serial data coming from arduino and generate charts. 
4. Create a tweet node in node-red to pass the data to twitter in form of tweet.

# **Approaches/Method**
***
For this Lab harshil and I teamed-up. We used all the sensors covered in previous ICP's and connected them to arduino board and pushed all the sensor data to arduino and node-red and then tweeting the results. This Harshil's wiki [link](https://github.com/Harshilpatel134/IOT/wiki/LAB-2).

# **Workflow**
***
1. Connecting all the sensors to arduino board.
2. Writing a code.
3. Creating a node-red flow for.
4. Displaying the results of different sensors on dashboard.
5. Tweeting the results of sensors on twitter.

# **Circuit Diagram**
***
![Images](https://drive.google.com/open?id=17aZ8BA4Bd0QvDr2b_tgSyNKQvNrLPd--)
# **Conclusion**
***
In this ICP we learned to push the sensor data to the arduino board and then creating a node-red flow and displaying it on dashboard and tweeting the results.