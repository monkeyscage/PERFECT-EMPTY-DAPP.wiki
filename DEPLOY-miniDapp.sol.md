Open Mist Browser, specifically go to ETHEREUM WALLET at https://wallet.ethereum.org

(find latest release [HERE](https://github.com/ethereum/mist/releases)).

choose **testnet** from the top menu.

click on menu button > **CONTRACTS**.

click on button > DEPLOY NEW **CONTRACT**.

copy/paste the [miniDapp.sol](https://github.com/monkeyscage/PERFECT-EMPTY-DAPP/blob/master/miniDapp.sol) code to the text area.

Mist will compile the code, once done you will see a **dropdown menu** on the right side of the screen.

Select **miniDapp** from the drop down menu.

Scroll to the bottom and click > **DEPLOY**.

Wait to see the transaction complete on the wallets page.

Now you need your **CONTRACT ADDRESS**, click on the transaction, and open the newly created CONTRACT.

On the right side of the screen you should see the button **COPY ADDRESS**.

Now you must substitute your new address to [miniDappInterface.js](https://github.com/monkeyscage/PERFECT-EMPTY-DAPP/blob/master/js/miniDappInterface.js) (there are two addresses you must substitute with your new one).

The last thing is the interface. If you don't modify the miniDapp, web3.js will be able to access its functions.

**If instead you modify it:**

Under the button where you copied your address from, click > **SHOW INTERFACE**.

Now you can copy your interface, and paste it into [miniDappInterface.js](https://github.com/monkeyscage/PERFECT-EMPTY-DAPP/blob/master/js/miniDappInterface.js) in place of the old one.

Your new miniDapp is now connected!

You are totally into Ethereum!


