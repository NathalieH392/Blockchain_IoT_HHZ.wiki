# 1. Google Fit API


# 2. Node Red
In the first step the node red implementation consists of an input button which in this case lets you either manually or automatically inject data. In this context clicking on this button starts the whole application. The next step is about initializing an object by allocating a specific number of steps (= miles/kilometers) to it.

The following step is about posting the number of steps into the IoT Platform (output) and showing it in the debug menu. Afterwards another input variable is using the former information of steps and passes it towards the current object by updating its step status. At the same time we are transforming the steps into a JSON type. Before checking whether the status of steps is higher or lower compared to the previous value, the new value needs to be taken out of the object. When having the data, it is important to check if the current number is higher than its previous or not. If the number is higher, we will get the answer that this new value is working. If the number is lower, we receive the feedback that this number is not working.

This little demo demonstrates us how a possible solution could look like. So, if the new value of mileage status is higher than the previous one, the new value will be written down in the Blockchain. If that is not the case, there will be no change to the Blockchain. Instead, the supervisor will be alerted that someone tried to manipulate its mileage status. 

Bild der Node Red Implementierung
![](https://picload.org/image/raoaiwda/bildschirmfoto2016-12-12um13.4.png)

Click [here](http://hhz-steps-app.mybluemix.net/red/#flow/58e28b68.683b0c) to open the Node Red Editor!