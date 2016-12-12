# 1. Prototypical implementation in general
hier sollten wir nochmal schreiben, dass wir anstatt Km Stände - Schritte verwenden

# 2. Google Fit API

# 3. Node Red Implementation
To start the overall Node Red application, we had to use an _inject input_ with the possibility to click a **start button** there. Once the button was clicked, the _GoogleFit function_ is executed and connects to a smartwatch. This smartwatch saves the number of steps walked each day. Within this function, the application asks for the step count from the smartwatch for a given time - we determined. After getting the number of steps, the function saves these into an array. The http request simply illustrates that a _post function_ is used in this case.

The next step _- device payload -_  is about getting the number of steps from the array. Once you deployed the Node Red application, it always starts with asking for the first number within the array. If you click the inject input button once again, this function will deliver the second number from the array. The number of steps will be returned in JSON format. After this step the flow has to be separated because the number of steps has to be sent to the IBM IoT Platform to continue working with it and this number has to use the _Mail Text_ function to send this information to partners who have to verify this number in the next step. This is done by using the _mail_ application of Node Red. In this case Node Red creates an Email with the number of steps and sends it to one auditor, so that the number of steps can be approved.

In the next part it starts with receiving the number of steps from the former step as well as constantly looking at the inbox from our mail account, if the auditor has confirmed the new value of steps we sent him. This auditor acts according to the blockchain idea, because it checks whether the new value submitted is valid or not. At the same time the technology itself decides whether the new submitted value of steps is higher than the previous number. That means we have eventually two authorities that check the new value of steps that were just uploaded. In node red this is both implemented using the _switch_ possibility. In the case of the email part, this function is looking at each new email received and searches if this mail contains the phase "ich stimme zu". If that is true, the output will be: "Konsens erreicht". If not, the number was not approved by the auditor and there is "Kein Konsens erreicht". Same is true for the second part in which the car itself checks if the new value is working. If the number of steps that was just submitted is higher than the previous number, we will receive a notification that the new number "is working". If that is not the case, the answer will be: "this new value is not valid".

All these information are displayed within the debug frame of the Node Red application.

Illustration of the Node Red Implementation:
![](https://picload.org/image/raoaiwda/bildschirmfoto2016-12-12um13.4.png)

Click [here](http://hhz-steps-app.mybluemix.net/red/#flow/58e28b68.683b0c) to open the Node Red Editor!