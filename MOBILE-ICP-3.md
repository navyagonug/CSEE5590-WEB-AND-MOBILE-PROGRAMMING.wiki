# PROBLEM STATEMENT
 Earthquake Info App: Create a mobile application with the following requirements.
1. The main activity should be a list of earthquakes with information as shown below
2. On clicking any item Earthquake, the user mustbe directed to the webpage of USGS which contains further information about the earthquake in the web browser. 
3. Follow all the three TODO instructions in the QueryUtils.javafile and two more TODO instructions in the EarthquakeActivity.javafile and AndroidManifest.xmlto complete the functionality.

## API ENDPOINT

API endpoint: https://earthquake.usgs.gov/fdsnws/event/1/

# Approach
Initially, I have downloaded the source code that has been provided and I have followed TO-DO instructions. As per the instructions, I have performed modifications for three files. These files are,
1. QueryUtils.java

2. EarthquakeActivity.java

3. AndroidManifest.xml
To get the internet access, the following line has been added

<uses-permission android:name="android.permission.INTERNET" />  

After building and running, the output of the emulator is as follows,

Since the API calls are made use of, A click on it redirects to the original website