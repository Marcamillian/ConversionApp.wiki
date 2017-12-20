In the interest of decoupling the code to make it reusable I have tried to separate out the specifics of the implementation from the helper modules.

The following is a breakdown of the code in the client main.js file

As I am grabbing DOM elements to manipulate - I contain all the code inside the window.onload function (to ensure that the page elements exist before my code is run.

## Grabbing the DOM elements

Here I define the references to the DOM elements that I will be using to display information to the player and receive their input.

![](https://www.marcamillian.com/projects/ConversionApp/DOMElements.png)

| Element | Variable Name | Description |
| :------ | :----- | :---------- |
|**Dark blue div** | |Container for the label showing the currency|
|**grey-blue h2:** | currLabelTop/Bottom |Label showing the name of the currency|
|**purple img**|top/bottomCurrRevealButton| trigger for showing the currency select div|
|**pink input** |curr1Input/curr2Input|takes the number entered by the user and converts it to the other currency - displaying it in the opposite currency input box|

| Element | Variable Name | Description |
| :------ | :----- | :---------- |
|**bright blue div**| currPopupTop/Bottom|Slides into screen from the top/bottom as appropriate to allow user to see the currency select options|
|**yellow button**|currSelectButtonsTop/Bottom| Button to select a different currency for the top/bottom as appropriate|
|**green img**|| Shows the currently selected currency in the list. Hidden when the currency isn't selected|
|**pale green p**|| Displays the name of the currency in the selection list|

| Element | Variable Name | Description |
| :------ | :----- | :---------- |
|**red div** | updateDialog |Slides into screen from top to notify user of an updated/waiting service worker| 
|**orange button**| updateInstallButton | Send a message to the waiting service worker to take over from the currently working service worker & refresh the page|
|**pale orange button**|updateDismissButton | Dismiss the popup and keep using the currently working service worker|

 