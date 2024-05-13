Here I will explain about the project

### Q: How to inject the element?
**A**: Use this code in the console and see that the element has appended:\
const script = document.createElement("script");\
script.src = "https://cdn.jsdelivr.net/gh/sharonNissanov/weather-app-div@main/solutions/appendDynamicWeather1.js?targetID=content"; \
document.body.append(script);


**A**: I opted for https://www.weatherapi.com/, its a weather API that offers reduced data payload,\
is free to use, and provides a forecast for 14 days ahead.

### Q: Which weather API did I use and why?
**A**: I opted for https://www.weatherapi.com/, its a weather API that offers reduced data payload,\
is free to use, and provides a forecast for 14 days ahead.

### Q: Why did I decide to deploy the project with Netlify?
**A**: I initially attempted to use fetch, but I wanted to find the most elegant way to inject the dynamic weather div.\
Using an iframe proved to be a much more flexible solution.

### Q: What should you check before injecting the div with divId?
**A**: Before injecting the div with the specified divId, it's essential to ensure that the target element is visible or that its display property is not set to none. This check helps prevent injecting elements into hidden or non-visible areas of the page, ensuring that the injected content is displayed correctly and consistently to users.

### Q: On which webpages have I successfully injected the script?
**A**: [youtube](https://www.youtube.com/), [stackoverflow](https://stackoverflow.com/) ,https://adikastyle.com/, https://www.asos.com/, https://www.ynet.co.il/

### Q: what would I improve?
**A**: 1. Utilize the language API to create a dropdown menu containing all available languages. \
This would enhance user-friendliness by providing a more intuitive and accessible way for users to select their preferred language. \
 **2.** Add an info icon next to the input field to provide additional information about the input.\
This information could include guidance such as "You can enter the name of a city or its coordinates,\
then press Enter or click on the screen to proceed."\
This ensures that users have clear instructions on how to interact with the input field.

### Q: Why did I use addEventListener('change') instead of addEventListener('input')?
**A**: The reason for using addEventListener('change') instead of addEventListener('input') is to control\
when the API call is triggered based on user interaction. \
The input event is triggered continuously as the value of an input element changes while the user interacts with it,\
meaning it fires for every keystroke or change in the input.\
On the other hand, the change event waits for the input element to lose focus before firing,\
triggering the event only when the user has finished making their selection or modification.\
By using the change event, the API call is made only once, when the user has finalized their\
input and moves on to another part of the form or element, rather than triggering potentially\
numerous unnecessary calls for each keystroke or input change.


Feel free to contact me if you have any other questions.
