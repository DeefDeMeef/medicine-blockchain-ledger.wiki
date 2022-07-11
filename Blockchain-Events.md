# Blockchain Events

Hyperledger Fabric supports listening for multiple triggered event by the network. For example when something is created a user needs to get a notification. In my case I added a createPrescription event that is fired when a doctor prescribes medicine for the patient. The patient could get a notification with an alert that he can pick it up. I created this event as this:

On the smart contract when the function is called alert the target audience with the event name they are subscribed to.
![](https://imgur.com/VxBCLKA.png)

Let the users subscribe to all the events, if they are not in the target audience they wont get a notification.
![](https://imgur.com/0dCGBOR.png)

Now when you run the backend REST API you can see in the console log that a user is subscribed to the events like this:
![](https://imgur.com/rf5KIqj.png)