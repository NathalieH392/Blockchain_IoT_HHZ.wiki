# 1. Prototypical implementation in general
As already said, the topic of this project is saving the mileage status of cars using the Blockchain technology. Since we were not able to test this idea with real cars, we decided to use the step counts from a smartwatch instead. This is because it enabled us to "kind of" simulate our idea and demonstrate a possible scenario of it using the Google Fit API and Node Red. The counting step scenario is basically like the mileage status of cars. We are getting the number of steps per day from a smartwatch and check whether this number of steps is higher than the previous number of steps. However, we are aware of the fact that the number of steps always starts at **zero** once a new day begins. Nevertheless, we decided to choose this scenario to demonstrate our idea of making _private car selling more secure and more transparent_ by constantly writing the mileage status in a Blockchain. Additionally an auditor has to check wether the milage status is correct or not (for simulating the different auditors of a blockchain). <br>

![](https://picload.org/image/raoodcpg/architecture.png)
<br>

# 2. Google Fit API
The Google Fit API could be accessed on two different ways:

1. Android API
2. REST API.

We used the REST API (web service) to get the data of a Sony Smartwatch 3. 
Before accessing the fitness data you have to do several steps.

1. Read the digital fingerprint of the smartphone with Android Studio
2. Add the smartphone to Google developers (with the digital fingerprint)
3. Allow the Google fit API to be accessed by web services
4. Generate a bearer token (oAuth) for authenticate the request of the Google fit data

Now the steps could be requested (POST request) with the following syntax:

1. URL: 
_https://www.googleapis.com/fitness/v1/users/me/dataset:aggregate;_

// Accessing the right API

2. Authentication:

 _headers: {_
    _"Host": "www.googleapis.com",_
    _"Authorization": "Bearer ya29.Ci-xA0nN4ft2cMB21KhC3wv6jW46JBaomD3x12RrwlaJQBR8ZFPKIJtdVW8xR1b46w",_
    _"Content-type": "application/json"_
  _};_
  
// The Authorization Bearer (starting with ya29.) has to be changed every 3600 seconds. 

3. POST request:

_{"aggregateBy": [{_
    _"dataTypeName": "com.google.step_count.delta",_
    _"dataSourceId": "derived:com.google.step_count.delta:com.google.android.gms:estimated_steps"_
  _}],_
  _"bucketByTime": { "durationMillis": 86400000 },_
  _"startTimeMillis": 1475272800000,  _
  _"endTimeMillis": 1476914400000 };_
  
//  Start and end time in milli seconds
  
4. Output:
_console.log(response.bucket[0].dataset[0].point[0].value[0].intVal);_

// This will provide the value of the first step count in the array.
<br><br>

# 3. Node Red Implementation
To start the overall Node Red application, we had to use an _inject input_ with the possibility to click a **start button**. Once the button is clicked, the _GoogleFit function_ is executed and connects to a smartwatch (in our case Sony Smartwatch 3). This smartwatch saves the number of steps walked each day. Within this function, the application asks for the step count from the smartwatch for a given time which we determined. After getting the number of steps, the function saves these into an array. The _http request_ simply illustrates that a **post** function is used in this case.

// POST Request for Accessing the Google fit data (similar to the request in the Google Fit section in this Wiki)
_msg.url= "https://www.googleapis.com/fitness/v1/users/me/dataset:aggregate" ;_

_msg.method ="POST" ;_

_msg.headers = {_
    _"Host": "www.googleapis.com",_
    _"Authorization": "Bearer ya29.CjCyA4n9rMVDiWpZV2HFZBe4oWG7bggYO4zN4_jqn27KJkyf-rmRNlWANeET0A2hRrU",_
    _"Content-type": "application/json"_
    _};_

// The Authorization Bearer (starting with ya29.) has to be changed every 3600 seconds. 
     
_msg.payload= {_
  _"aggregateBy": [{_
    _"dataTypeName": "com.google.step_count.delta",_
    _"dataSourceId": "derived:com.google.step_count.delta:com.google.android.gms:estimated_steps"_
  _}],_
  _"bucketByTime": { "durationMillis": 86400000 },_
  _"startTimeMillis": 1475272800000,_
  _"endTimeMillis": 1476914400000 };_
     _return msg;_

//  Start and end time in milli seconds

The next step _- device payload -_  is about getting the number of steps from the array. Once you deployed the Node Red application, it always starts with asking for the first number within the array. If you click the inject input button once again, this function will deliver the second number from the array. The number of steps will be returned in JSON format in an MQTT message. After this step the flow has to be separated because the number of steps has to be sent to the IBM IoT Platform to continue working with it and this number has to use the _Mail Text_ function to send this information to partners who have to verify this number in the next step. This is done by using the _mail_ application of Node Red. In this case Node Red creates an Email with the number of steps and sends it to one auditor, so that the number of steps can be approved.

// Loading all steps into the stepcountarray

_var stepCountArray = [];_
_for(var i = 0; i < msg.payload.bucket.length; i++){_
  _stepCountArray.push(msg.payload.bucket[i].dataset[0].point[0].value[0].intVal);_
_}_
_msg.payload = stepCountArray;_
_return msg;_

In the next part it starts with receiving the number of steps from the former step as well as constantly looking at the inbox from our mail account, if the auditor has confirmed the new value of steps we sent him. This auditor acts according to the blockchain idea, because it checks whether the new value submitted is valid or not. At the same time the technology itself decides whether the new submitted value of steps is higher than the previous number. That means we have eventually two authorities that check the new value of steps that were just uploaded. In node red this is both implemented using the _switch_ possibility. In the case of the email part, this function is looking at each new email received and searches if this mail contains the phase "ich stimme zu". If that is true, the output will be: "Konsens erreicht". If not, the number was not approved by the auditor and there is "Kein Konsens erreicht". Same is true for the second part in which the car itself checks if the new value is working. If the number of steps that was just submitted is higher than the previous number, we will receive a notification that the new number "is working". If that is not the case, the answer will be: "this new value is not valid".

All these information are displayed within the debug frame of the Node Red application.

The source code of this Node Red Implementation can be found [there](https://github.com/NathalieH392/Blockchain_IoT_HHZ/blob/master/NodeRed_DEMO.json).

Illustration of the Node Red Implementation:

![](https://picload.org/image/raoaiwda/bildschirmfoto2016-12-12um13.4.png)

Click [here](http://hhz-steps-app.mybluemix.net/red/#flow/58e28b68.683b0c) to open the Node Red Editor!
<br><br>

# 4. Possible User Interface (Prototype)

In order to visualize our solution and to test the user value of our blockchain IoT app, we have build a low-fidelity, but clickable prototype.

We used [Axure](https://www.axure.com/) to create our prototype. Axure is a wireframing, prototyping, documentation and specification software tool.

**Case 1: Successful vehicle identification number proof**

[Prototype_Successful](http://z9e7gn.axshare.com/success_autoscout24.html)

**Case 2: Failed vehicle identification number proof**

[Prototype_Failed](http://z9e7gn.axshare.com/fail_autoscout24.html)

For our test case we have assumed, that the solution is already developed and implemented as a widget at partner websites, like [autoscout24.de](https://www.autoscout24.de/).

![](https://picload.org/image/raoolcig/autoscoutwidgetimplementation.png)

The widget then links to our own MileChain website, where the user can prove the validation of its car mileage. 
In general the design is kept simply and can be expanded later, based on user research and with new features. 

![](https://picload.org/image/raooliog/landingpage.png)

As soon as the user want to see the mileage history, he needs to provide the vehicle identification number. We have chosen the vehicle identification number, because in most cases it is a non-public ID, which only selected persons possess (e.g. the car owner).
To test the mileage, the potential buyer needs to get the ID from the current car owner. 

![](https://picload.org/image/raooliii/finabfrage.png)

When the proof was successful, the user gets access to an overview ...

![](https://picload.org/image/raoolipi/ubersicht.png)

... as well as all entries, which has been written into the blockchain.

![](https://picload.org/image/raooliwo/einzelsicht.png)

If the user types in a wrong ID, the access will be denied.

![](https://picload.org/image/raoolpal/bildschirmfoto2016-12-12um18.3.png) 
