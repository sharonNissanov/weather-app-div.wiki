Here I will explain about the project

### Q: what weather api did i use and why?
**A**: reduce data, free, display forecast of 14 days .......

### Q: Why have I decided to inject the dynamic element the the start of the target element (prepend)?
**A**: 

### Q: what should you check before you enject the div with divId?
**A**: you should make sure that the target id is visible or its display property is not none


### Q: where have i tried to inject the element?
**A**:

### Q: what would I improve?
**A**: Utilize the language API to create a dropdown menu containing all available languages. \
This would enhance user-friendliness by providing a more intuitive and accessible way for users to select their preferred language.

### Q: what were the difficulties in this development?

### Q: Why did I use addEventListener('change') instead of addEventListener('input')?
**A**: The reason for using addEventListener('change') instead of addEventListener('input') is to control when the API call is triggered based on user interaction. \
The input event is triggered continuously as the value of an input element changes while the user interacts with it, meaning it fires for every keystroke or change in the input.\
On the other hand, the change event waits for the input element to lose focus before firing, triggering the event only when the user has finished making their selection or modification.
By using the change event, the API call is made only once, when the user has finalized their input and moves on to another part of the form or element, \rather than triggering potentially numerous unnecessary calls for each keystroke or input change.


Feel free to contact me if you have any other questions.
