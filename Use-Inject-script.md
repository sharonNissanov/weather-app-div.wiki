
in order to inject the Dynamic Weather div into the webpage using a script tag, \
set the targetID parameter to the div id. \
 the targetID  is the id of the target element which Dynamic Weather div logic will be injected into.
use this code in the console of the webpage. 


const script = document.createElement("script"); \
script.src = "https://cdn.jsdelivr.net/gh/sharonNissanov/weather-app-div@main/solutions/injectDynamicWeatherDiv.js?**targetID**=content"; \
document.body.prepend(script);
