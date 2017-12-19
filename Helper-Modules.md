I have separated various pieces of my code into modules using the revealing module pattern - e.g.

    const someModule = function SomeHelper(){
      const privateFunction = ()=>{ console.log("something secret") }
      const publicFunction = ()=>{ console.log("something public")}
      return { publicFunction }
    }()


This was primarily with a view to separating out into modules in the future for better unit testing and try to keep me focused on decoupled code.

Below are the modules I have used and the functions they make public

## displayHelper ##
| function | Description |
| :------- | :---------- |
| showCurrSelect( buttonClicked, otherButtons) | Add the selected class to the currency select button and clear it from the other buttons (show which currency is selected |
| revealPopup(element) | Add "active" class to provided pop-up element to show it on screen |
| hidePopup(element) | Remove "active" class from provided pop-up element to hide it from view | 
| updateCurrencyLabel(element, newText) | Change the innerText at of the provided element to the newText |
| generateCurrSelectButton(currLabel, selected) | Generate a new html button with the nested <p> element with the currLabel text and the checkmark image (including appropriate selected tag for visibility defined by boolean selected argument)|
| emptyElement(element) | Remove all children from the provided element | 

## networkHelper ##
| function | Description |
| :-----   | :-----      |
| getRates() | Makes a call to the network to retrieve the latest conversion rates from the express HTML endpoint| 

## conversionHelper ##
| function | Description |
| :------- | :---------- |
| setRates(newRates) | Takes JSON object of conversionRates & stores them in a private variable |
| convertValue({sourceValue, sourceCurrency, targetCurrency}) | Converts a value in the source currency to the target currency using private rates list |
| getCurr(currIndex) | A private curr array holds the currencies selected for conversion - this returns the string that is selected for either the top conversion box (currIndex = 1 curr[0]) or bottom conversion box (currIndex = 2 curr[1]) |
| setCurr(currIndex, newCurr) | Sets the value of the string in the above mentioned curr array to be the newCurr string |
| updateConversions(convertValue, sourceCurrency) | designed to update the values of the input boxes after a new currency is selected. Returns an object with keys 'top' and 'bottom' giving the convertValue in the two currencies stored in the private curr array |

## serviceWorkerHelper ##
| function | Description |
| :------- | :---------- |
| (workerLocation, updateUI, updateTriggerEl) | Constructor that makes the call to get the service worker file (based on workerLocation argument) and registers the service worker.<br><br>Listens for service worker status change and calls displayHelper.revealPopup on the provided updateUI element. <br><br>Sets click listener on the provided updateTriggerEl to reload the page and trigger the waiting service worker to take over. |

## 
