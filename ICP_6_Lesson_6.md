# **Introduction:**
This lab introduced various function nodes like Switch, Change, Range, RBE, and input/output nodes related to WebSocket, HTML, and MQTT. 
1. Switch node is like an if-else statement, it will send output to the respective payload according to the set condition.
2. Change node will change the input to the output set in the Change Node.
3. Range Node will change the range of the input values. It can be used to scale up or scale down values.
4. RBE Node will give output only if it is different from the previous input. You can set the tolerance for the same. In the demo you will see that when value is greater than 10% of previous value, it will display in the payload.
5. 

# **Objectives:**
1. To provide demos of function nodes like Switch, Change, Range, RBE, and input/output nodes related to WebSocket, HTML, and MQTT.
2. To combine all the flows and create a useable flow.

# **Approaches/Methods:**
Our approach was to execute the examples step by step. First, we started with the Switch function using Random Number generator, then we created flow for Change and RBE. Flows for HTML, WebSocket and MQTT followed. MOTT setup was lengthy and required a lot of installations. We then, created videos for each demo and then proceeded with the combined flow.

# **Workflow:**
## Switch:
1. Pull out a inject node, Switch function node, General function node, 4 debug nodes.
2. Configure the inject node as a timestamp.
3. Take a function node to edit and type a JavaScript code to generate a random number. Connect this node to the Switch Node.
4. In Switch Node set the conditions you require. We have used < 50, = 50, > 50. Connect the respective payloads to the switch output. 
5. Deploy the code and activate the inject node to get the output in the debug window. 

## Change:
1. Pull the inject node and set it to string mode. Type the required string. For.eg. "Hello"
2. Take a Change Function node, In payload, add the string that you want in output. For. eg. "Good Morning".
3. Connect the debug node at the end. Deploy the flow and check the output.
4. You will see the string has changed from Hello to Good Morning.

## Range:
1. Add 3 input nodes with some numeric values.
2. Place a Range node, and connect debug node to it.
3. In Range node, set the map input range to result range. 
4. Deploy the flow and check the output. Numbers in the input range will be scaled to output range. 

## RBE:
1. Place a timestamp and a random number generator function as in switch function.
2. Pull an RBE function and set it to "block unless value is greater than" in the mode tab. Set any percent value.
3. Deploy the code and activate the inject. It will block the values which are less than 10% the previous value and only display values greater than 10%.

# **Flow Diagram:**
1. Switch Node Demo

![SwitchNode](https://i.ibb.co/58fLrfq/Random-number-generator.png)

2. Change Node Demo

![ChangeNode](https://i.ibb.co/92SVynR/Change-Node-Demo.png)

3. Range Node Demo

![RangeDemo](https://i.ibb.co/JpXk4h2/Range-Demo2.png)

4. 

# **Parameters:**

# **Video:**
1. Demo of Switch Function and Change Node Function

   [Switch_Node_Change_Node](https://youtu.be/nM7kBdDlA3Q)
2. Demo of Range Function

   [Range_Demo](https://youtu.be/GSaech2ZHOM)
3. 

# **Evaluation and Discussion:**