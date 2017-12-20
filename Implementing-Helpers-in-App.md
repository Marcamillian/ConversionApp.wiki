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

 
## Instantiate helpers ##
The display, network and conversionHelpers don't require arguments - they are just instantiated.

The serviceWorkerHelper requires 3 things
- the path to the sw.js file
- a reference to the element that is shown when a waiting service worker is detected
- a reference to the element that will be clicked to trigger the update

## Implementation specific functions ##

I create a function ** currSelectCallback** that handles when the currency select buttons (yellow buttons in the above diagram) are clicked. 
This function 
- update the UI to show the checkmark next to the button in the currency select list
- update the label (light blue h2 in above diagram) to show the new currency
- update private curr variable (bottom or top) in the conversion helper to the newly clicked currency
- get the values of the top and bottom currencies as per the internal private variables in the conversionHelper
- update the currency input elements (pink input in above diagram) with these updated conversion values

Call to get the new rates from the network helper *networkHelper.getRates()** which returns a promise. When this promise resolves
- set the conversionHelpers internal list of conversionRates
- Get the names of all the currencies from the retrieved rates JSON object.
- Empty the list of currency buttons in the currency UI
- Add new buttons to the currency select div (bright blue div above) representing the new currencies retrieved from the server. (adding a click event listener with the currSelectCallback defined above)
- Update the list of array of currencyButtons (yellow buttons above)

Add a click event listener to the button (light orange button) to dismiss the updatePopup (red div)

Add keyup event listeners to the currency input boxes (pink above) so that the other box's contents are updated when a value is entered

Add click event listeners to the currency dropdown buttons (purple img) to show the currency select buttons (bright blue div)


