# 1. APIs
(z.B. Google Fit)

# 2. Node Red
In the first step the node red implementation consists of an input button which in this case lets you either manually or automatically inject data. In this context clicking on this button starts the whole application. The next step is about initializing an object by allocating a specific number of steps (= miles/kilometers) to it.
`// Array of pseudo random temperatures
var steps1 = [1587,1724,1881,2000,2105,2321,2411,2222,1908,1301];


// Counter to select from array.
var counter1 = context.get('counter1')||0;
counter1 = counter1+1;
if(counter1 > 9) counter1 = 0;
context.set('counter1',counter1);

// Create MQTT message in JSON
msg = {
  payload: JSON.stringify(
    {
      d:{
        "steps" : steps1[counter1],
      }
    }
  )
};
return msg;
`


Bild der Node Red Implementierung

http://hhz-steps-app.mybluemix.net/red/#flow/58e28b68.683b0c

# 3. Car Lease Demo der IBM
Text Text

# 4. to be continued...