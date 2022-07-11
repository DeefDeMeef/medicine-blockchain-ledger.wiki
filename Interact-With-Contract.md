# Interacting With The Smart Contract

The interaction with the Fabric smart contract is somewhat similar to Solidity smart contracts. First you deploy the chain code and then you can call these functions externally if you are connected to the right network of course. 

What makes it a lot nicer with Fabric is that you deploy the contract on the network and then process it in the application. In Solidity you have to create an AIF and deploy the contract on a network which makes development a lot more tedious. At first I found Fabric very difficult because I just didn't understand what was happening but after some help from fellow students and Marcio it was easier to understand.

How we use the contract is through a REST API, this API makes contact with the contract through CRUD operations and then executes functions of this contract. 

Below an example of 1 function that I call and use in the application.

```js
app.get("/rest/participants/:participantId/prescriptions", async (req, res) => {
  const validToken = await network.validateToken(req, oAuth2Client, OAuth2Data); // validate user by token

  if (!validToken) {
    res.status(401).json({ message: "invalid token" });
    return;
  }

  let networkObj = await network.connectToNetwork(req.params.participantId); // check if the users has access to the network

  if (networkObj.error) {
    res.status(400).json({ message: networkObj.error });
    return;
  }

  let invokeResponse = await network.query(networkObj, req.params.participantId, "queryPrescriptions"); // here we call the contract function called queryPrescriptions

  if (invokeResponse.error) {
    res.status(400).json({ message: invokeResponse.error });
  } else {
    console.log("res: ", invokeResponse);
    console.log("networkObj: ", networkObj);
    res.setHeader("Content-Type", "application/json");
    res.status(200).send(invokeResponse);
  }
});
```

```js
exports.query = async function (networkObj, id, query) {
    try {

        let response = await networkObj.contract.submitTransaction(query, id); // here we actually call the contract function
        await networkObj.gateway.disconnect();
        return response.toString();
    } catch (error) {
        let response = { error: 'the following errors ocurred: ' };
        for (var key in error) {
            response.error += key + ' - ' + error[key];
        }
        return response;
    }
};
```

```js
// This is the contract function that is fired in the code block above
async queryPrescriptions(ctx, id) {
    // filtering only prescriptions
    let queryString = {
      selector: {
        type: "Prescription",
        $or: [{ doctorId: id }, { patientId: id }],
      },
    };

    let resultsIterator = await ctx.stub.getQueryResult(JSON.stringify(queryString));

    let allResults = [],
      count = 0;

    while (true) {
      let res = await resultsIterator.next();
      if (res.value && res.value.value.toString()) {
        let jsonRes = {};
        jsonRes.key = res.value.key;
        jsonRes.record = JSON.parse(res.value.value.toString("utf8"));
        allResults.push(jsonRes);
      }

      if (res.done) {
        await resultsIterator.close();
        break;
      }
    }
    return JSON.stringify(allResults);
  }
```