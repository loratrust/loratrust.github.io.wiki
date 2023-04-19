## Configuring Metamask for LoRaTRUST demo

**Warning**: This Metamask guide is intended to work with [LoRaTRUST Demo 2](http://demo2.loratrust.com/), but it doesn't assure security of the data you might have with Metamask. We recommend you to take care of your Metamask account, doing backups and ensuring no information is lost.


### Demo expected behavior

The demo is going to run in both scenarios, with and without Metamask:

- Without Metamask, only read blockchain operations are available.
- With Metamask, read and write operations are available.

With the current state of the demo, it is expected to be operated through a desktop computer, but it is not for mobile devices.

### Future work

- Improve usability. Metamask is going to be replaced with a simple login user password account that would be mapped to an Ethereum address account.
- Facilitate its interaction with mobile devices.
- Improved verification of private data, which is going to be anchored in the blockchain.

### Download Metamask

If you intend to use LoRaTRUST demo app with a browser such as chrome, Firefox, brave, edge or opera; Metamask is going to work for you.

Go to [Metamask web page](https://metamask.io/) and click to the download button.

### Metamask configuration

#### Scenario 1: TODO

Assuming a new Metamask

#### Scenario 2: Forgot password method

When Metamask login is displayed click on forgot password method, which will start the "Secret Recovery Phrase", ensure it is selected the "12-word phrase"

Then copy the seed in the first field (1): `please goddess penalty toddler jungle must slow pelican ladder fuel section south`

It should complete the 12 fields automatically

Set a password, confirm it and then click Restore button

![](https://github.com/loratrust/loratrust.github.io/blob/main/img/wiki/ab3f84bd-7ae9-4ac3-8dfd-7fb169dfbcb6.png)

Add network manually

![](https://github.com/loratrust/loratrust.github.io/blob/main/img/wiki/405017b8-2084-421e-80f4-8d03b0060505.png)

Fill it according to the following information:

- Network name: demo2.loratrust.com
- New RPC URL: http://demo2.loratrust.com:18545
- Chain ID: 1337
- Currency symbol: LC

![](https://github.com/loratrust/loratrust.github.io/blob/main/img/wiki/02b7b2a1-9f95-4239-8f79-07a14a6b4762.png)

You will see a message such as the following, click on Switch to demo2.loratrust.com

![](https://github.com/loratrust/loratrust.github.io/blob/main/img/wiki/a411fac2-e444-45ec-9ad3-da8aded3cc31.png)

At some point, when you enter demo2.loratrust.com you will need to connect the Metamask, click next, and then connect

![](https://github.com/loratrust/loratrust.github.io/blob/main/img/wiki/08768259-2499-4cc8-ade4-174fc0d5501a.png)

#### Scenario 3: Oops! Something went wrong

Your current Metamask could be in this broken state

It tries to connect to a network but fails, then it shows:

![](https://github.com/loratrust/loratrust.github.io/blob/main/img/wiki/e2d59649-5d0f-4090-90fc-ee4023a07e63.png)

Click on Switch networks, then click Ethereum Mainnet, and then you are ready to continue to the "Scenario 2: Forgot password method"

![](https://github.com/loratrust/loratrust.github.io/blob/main/img/wiki/bc59a658-1a94-4e58-94e6-0acbe74ccdb8.png)

If you are in trouble to find "forgot password", click on your account and then lock it:

![](https://github.com/loratrust/loratrust.github.io/blob/main/img/wiki/7f2b8fb4-a6b2-441a-8893-10cd1c565dd9.png)
