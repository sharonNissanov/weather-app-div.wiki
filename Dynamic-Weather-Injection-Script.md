Dynamic Weather Injection Script
## What the Script Does?
This project provides a JavaScript script (solutions/appendDynamicWeather1.js) that dynamically injects an iframe containing weather data into a specified HTML element on a webpage. The weather data is fetched from a weather app deployed on Netlify and displayed within the iframe.

## Why the Script is Useful?
This script is useful for web developers who want to easily incorporate weather data into their websites.\
By simply including the script and specifying the target HTML element, developers can display weather information to their users quickly and efficiently.

## How To Get Started with the Script? 
1. Include the Script: Add the following script tag to your HTML file to include the injectScriptIntoDiv.js file:\
script.src = "https://cdn.jsdelivr.net/gh/sharonNissanov/weather-app-div@main/solutions/appendDynamicWeather1.js?targetID=content";
2. Specify the Target Element: Call the injectScriptIntoDiv() function to inject the weather iframe into a specified HTML element.\
Optionally, you can provide the ID of the target element as a query parameter in the URL, like ?targetID=myElement.
3. Customize Styles (Optional): If desired, you can customize the styling of the injected iframe by modifying the setIframeContainerStyle() and setIframeStyle() functions within the script.

## Requirements
Internet connection to fetch the weather app.

## Need Help? 
If you need assistance or have any questions about using this script, please don't hesitate to reach out to me via email\
or by opening an issue on the [GitHub repository](https://github.com/sharonNissanov/weather-app-div).