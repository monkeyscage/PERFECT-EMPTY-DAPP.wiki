One of the basic functions needed in a dapp is to perform transactions, and check in real time their status.
The PERFECT EMPTY DAPP contains such kind of functions.

When you trigger a transaction this is a tipical example code:

>

> function set(){

>     contracts['miniDapp'].contract.setsimpleString("some-string",{from:""+web3.eth.accounts[selectedwallet], gas: 699999},function(err,transactionHash){

>     if(err){

>       console.log("Error: "+err);

>     }else{

>     we show a "loading icon"

>     $("#loadingico").show();

>     we enable the MESSAGE PANEL [orange, green, red] with a message containing the transactionHash

>     setMsg("orange","mining transaction: <a href='http://testnet.etherscan.io/tx/"+transactionHash+"' target='_blank'>"+transactionHash+"</a>","start");
>     
>     now we start the Transaction Manager, checking what is goin on on the blockchain every few seconds

>    checkTransaction("#loadingico",transactionHash,"SetSimpleString",699999,"thanks!");

>    }

>    });

> }

>



HOW DOES IT WORK?

checkTransaction("#loadingico",transactionHash,"SetSimpleString",699999,"thanks!");

where:

**"#loadingico"** specifies the object you want to hide at the end of the process. Once the transaction is performed and completed, you want to hide the "loading icon".

**transactionHash** is the transactionHash

**"SetSimpleString"** a CUSTOM code specific to the transaction you are performing. Once the transaction is executed this custom "SetSimpleString" will be sent to the function: **afterTransaction(transaction)** inside ![https://github.com/monkeyscage/PERFECT-EMPTY-DAPP/blob/master/js/mainDapp.js](mainDapp.js)
You can add further code there to be executed once the specific transaction is done.

**699999** the amount of gas sent sent along with the transaction, needed to know later if the transaction is complete or not (it will compare the gas sent with the gas spent, in case they are the same it means the transaction had problems!)

**"thanks!"** final custom message for Message Panel
