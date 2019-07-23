## 0. Introduction
This README explains the work I have done on my first internship at XYZ Technology.

Author: Eray Kurtuluş

## 1. How to set up a Bitcoin Lightning Node on a Raspberry Pi
### 1.1. Introduction
Lightning Network is an attempt to solve a few problems that the Bitcoin is suffering: scalability (number of transactions per second), speed (time required to confirm a transaction,), cost (fee to pay for each transaction).

The basic idea is to create a “channel” between 2 participants (let’s say A and B) and place some funds in, for example 1 BTC each. This requires a transaction on the Bitcoin blockchain, that locks the funds in a 2 multisig address.

A and B can now make as many transactions as they want “off-chain”, they just need to exchange an updated “balance-sheet”: that is transaction signed by the other party (so it’s missing one of the signatures) that is not propagated to the bitcoin mainnet (yet), and that pays the updated funds to the participants.

Because the transactions are stored “off-chain”, A and B don’t need to wait for a confirmation from the main blockchain (instant transaction) nor to pay a fee to the mainnet miners (low fees).

At any moment, a participant can make the balance-sheet “real”, signing the latest multisig transaction received from (and signed by) the other party, and broadcasting it as a regular Bitcoin transaction: the channel is now closed.

In this section, we're going to set up a Lightning Node that is connected to this network. We're going to experiment on the Bitcoin testnet blockchain. I've used a headless Raspberry Pi with a fresh Raspbian installation for this, but the steps are very similar on other Linux distributions.

### 1.2. Preparations
#### 1.2.1. Download and Verify the Bitcoin Testnet Blockchain on Your PC
We need to download the Bitcoin testnet blockchain and verify all the blocks and transactions to this date. Doing this on an Pi might take a long time. The testnet blockchain is currently ~30GB. We can download and verify the blockchain on our personal computer and then transfer the files to the Pi using scp. You may skip this and directly download and verify the blockchain on the device you want to set up as a Lightning Node. (Installation instructions will be more detailed for an Pi on the following sections)

Download Bitcoin Core from: https://bitcoincore.org/en/download/

Choose the right option depending on your OS.

Extract the archive and install the software as you normally do. 

Run bitcoind with the command `sudo bitciond -testnet` or -if you want to use the GUI- with the command `sudo bitcoin-qt -testnet` .

Start downloading and verifying the blockchain. Later, we will copy this to our Pi.

#### 1.2.2 Install Raspbian Lite to the Pi
Download the latest Raspbian Lite image from: https://www.raspberrypi.org/downloads/raspbian/

Write the image to an SD card, you may follow the instructions on: https://www.raspberrypi.org/documentation/installation/installing-images/

Create a file named `ssh` on the boot partition of the SD card so that we can SSH into the Pi from another computer and use the Pi "headless" (i.e. without a screen and a keyboard). You also need to create another file if you are planning to connect Pi to the internet using WiFi, you may search for it on the internet. I have used a wired connection.

Boot the Pi.

#### 1.2.3 Configure Your Internet Router
Each time your Pi is connected to your router, it gets a random local IP address from the router. And this address may be updated regularly (e.g. every 24 hours). Setting this to a fixed address will make it easier for us to find our Pi on the local network and also enable us to set up port forwarding. This configuration differs according to your router model, so you may need to look it up on the internet if you can't figure out how to do it on the interface.

Access your router and assign a fixed local IP address to your Pi. I've chosen `192.168.1.23` but you can choose any available address.

Then, we need to configure port forwarding on our router. Different applications use different network ports. When some computer on the internet wants to send messages to an application running on our Pi, it needs to know our router's public IP address. Let's say that our router has the public IP `1.2.3.4`. The remote computer sends messages to the address `1.2.3.4` and, say, the external port `4545`. Our router receives this message, and it has to know which computer on the local network listens for that message on which internal port. Configuring port forwarding is basically telling to the router "I want this local device to receive messages from that external port into this internal port.".

For the Bitcoin testnet, we want to listen to the port `18333`.

For the Lightning network, we want to listen to the port `9735`.

So, we need to set up port forwarding on our router and tell it "forward the messages you receive on port 18333 to my Pi's port 18333" and "forward the messages you receive on port 9735 to my Pi's port 9735". To do this, we should also tell the router our Pi's local IP address (remember that we've assigned a fixed address to our Pi).

Tinker with your router's settings and search for help on the internet if you can't figure out how to do it on your router.

Enable UPnP on your router. This enables some applications (like LND that we are going to use) to configure port forwarding automatically and also advertise their own external IP address to the network. If your router doesn't support UPnP, we can still do these manually.


### A. References
https://medium.com/coinmonks/bitcoin-lightning-network-run-your-node-at-home-for-fun-and-no-profit-da5b61be2ba9
https://stadicus.github.io/RaspiBolt/
