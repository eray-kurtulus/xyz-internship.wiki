## 0. Introduction
This README explains some of the work I have done on my first internship, at XYZ Technology.

Author: Eray Kurtuluş
***

## 1. How to set up a Bitcoin Lightning Node on a Raspberry Pi
### 1.1. Introduction
Lightning Network is an attempt to solve a few problems that the Bitcoin is suffering: scalability (number of transactions per second), speed (time required to confirm a transaction,), cost (fee to pay for each transaction).

The basic idea is to create a “channel” between 2 participants (let’s say A and B) and place some funds in, for example 1 BTC each. This requires a transaction on the Bitcoin blockchain, that locks the funds in a 2 multisig address.

A and B can now make as many transactions as they want “off-chain”, they just need to exchange an updated “balance-sheet”: that is transaction signed by the other party (so it’s missing one of the signatures) that is not propagated to the bitcoin mainnet (yet), and that pays the updated funds to the participants.

Because the transactions are stored “off-chain”, A and B don’t need to wait for a confirmation from the main blockchain (instant transaction) nor to pay a fee to the mainnet miners (low fees).

At any moment, a participant can make the balance-sheet “real”, signing the latest multisig transaction received from (and signed by) the other party, and broadcasting it as a regular Bitcoin transaction: the channel is now closed.

In this section, we're going to set up a Lightning Node that is connected to this network. We're going to experiment on the Bitcoin testnet blockchain. I've used a headless Raspberry Pi with a fresh Raspbian installation for this, but the steps are very similar on other Linux distributions.
***
### 1.2. Preparations
#### 1.2.1. Download and Verify the Bitcoin Testnet Blockchain on Your PC
We need to download the Bitcoin testnet blockchain and verify all the blocks and transactions to this date. Doing this on a Pi might take a long time. The testnet blockchain is currently ~30GB. We can download and verify the blockchain on our personal computer and then transfer the files to the Pi using SCP. You may skip this and directly download and verify the blockchain on the device you want to set up as a Lightning Node. (Installation instructions will be more detailed for a Pi on the following sections)

* Download Bitcoin Core from: https://bitcoincore.org/en/download/
* Choose the right option depending on your OS.
* Extract the archive and install the software as you normally do.
* Run bitcoind with the command `sudo bitcoind -testnet` or -if you want to use the GUI- with the command `sudo bitcoin-qt -testnet` .
* Start downloading and verifying the blockchain. Later, we will copy this to our Pi.

#### 1.2.2. Install Raspbian Lite to the Pi
* Download the latest Raspbian Lite image from: https://www.raspberrypi.org/downloads/raspbian/
* Write the image to an SD card, you may follow the instructions on: https://www.raspberrypi.org/documentation/installation/installing-images/
* Create a file named `ssh` on the boot partition of the SD card so that we can SSH into the Pi from another computer and use the Pi "headless" (i.e. without a screen and a keyboard). You also need to create another file if you are planning to connect Pi to the internet using WiFi, you may search for it on the internet. I have used a wired connection.
* Plug in the card and boot the Pi.

#### 1.2.3. Configure Your Internet Router
Each time your Pi is connected to your router, it gets a random local IP address from the router. And this address may be updated regularly (e.g. every 24 hours). Setting this to a fixed address will make it easier for us to find our Pi on the local network and also enable us to set up port forwarding. This configuration differs according to your router model, so you may need to look it up on the internet if you can't figure out how to do it on the interface.

* Access your router and assign a fixed local IP address to your Pi. I've chosen `192.168.1.23` but you can choose any available address.

Then, we need to configure port forwarding on our router. Different applications use different network ports. When some computer on the internet wants to send messages to an application running on our Pi, it needs to know our router's public IP address. Let's say that our router has the public IP `1.2.3.4`. The remote computer sends messages to the address `1.2.3.4` and, say, the external port `4545`. Our router receives this message, and it has to know which computer on the local network listens for that message on which internal port. Configuring port forwarding is basically telling to the router "I want this local device to receive messages from that external port into this internal port.".

> For the Bitcoin testnet, we want to listen to the port `18333`.  
For the Lightning network, we want to listen to the port `9735`.  

So, we need to set up port forwarding on our router and tell it "forward the messages you receive on port 18333 to my Pi's port 18333" and "forward the messages you receive on port 9735 to my Pi's port 9735". To do this, we should also tell the router our Pi's local IP address (remember that we've assigned a fixed local address to our Pi).

* Tinker with your router's settings and search for help on the internet if you can't figure out how to do it on your router.
* Enable UPnP on your router. This enables some applications (like LND that we are going to use) to configure port forwarding automatically and also advertise their own external IP address to the network. If your router doesn't support UPnP, we can still advertise our external IP manually by running LND with additional arguments.

#### 1.2.4. Configure Your Raspberry Pi
Connect to the Pi via SSH from a computer on the same network as the Pi using the command (for Linux): `ssh pi@192.168.1.23`, alter the local IP address according to the fixed address you have previously assigned to the Pi. The default username is `pi` and the default password is `raspberry`.
- Enter the command `sudo raspi-config`
- Change the default password for the user pi. `1`
- Next, choose update from the menu. `8`
- Network options `2`:  
You may give your Pi a name, like `raspibolt`, and configure your WiFi connection.
- Boot options `3`:  
Choose `Desktop / CLI` > `Console` and `Wait for network at boot`
- Localization `4`:  
Set your timezone and keyboard configuration.
- Advanced `7`:  
Choose `Expand Filesystem` and set `Memory Split` to 16.
- Exit by selecting `<finish>`, and answer `<no>` to the question.
***
**Adding a user, setting passwords**

* Update and then upgrade the system, and install some required packages:  

      sudo apt-get update  
      sudo apt-get upgrade  
      sudo apt-get install htop git curl bash-completion jq dphys-swapfile dirmngr --install-recommends

* We will use the main user "admin" instead of "pi" to make this guide more reusable with other platforms.  
`sudo adduser admin`  
`sudo adduser admin sudo`
* Set the password for the user root:  
`sudo passwd root`
* Reboot and login with the user "admin"  
`sudo shutdown -r now`
* The bitcoin and lightning processes will run in the background (as a “daemon”) and use the separate user “bitcoin” for security reasons. This user does not have admin rights and cannot change the system configuration.  
`sudo adduser bitcoin`
***
**Mounting the HDD**

To store the blockchain, we need a lot of space. As a server installation, the Linux native file system Ext4 is the best choice for the external hard disk, so we will format the hard disk, erasing all previous data. The external hard disk is then attached to the file system and can be accessed as a regular folder (this is called “mounting”).
- Plug your hard disk into the running Pi and power the drive up.
- Run the command `lsblk -o UUID,NAME,FSTYPE,SIZE,LABEL,MODEL` and get the 'NAME' for the main partition on the external hard disk.
- Format the external hard disk with Ext4 (use [NAME] from above, e.g `/dev/sda1`) using the command: `sudo mkfs.ext4 /dev/[NAME]`
- Copy the UUID that is provided as a result of this format command to a local text file on your PC.  
* Edit the fstab file and add the following as a single new line at the end (replace `UUID=123456`):  
`sudo nano /etc/fstab`  

      UUID=123456 /mnt/hdd ext4 rw,nosuid,dev,noexec,noatime,nodiratime,auto,nouser,async,nofail 0 2  

* Create the directory to add the hard disk and set the correct owner:  
`sudo mkdir /mnt/hdd`  
`sudo mount -a`  
`df /mnt/hdd`  (check if the hdd is mounted on /mnt/hdd)   

      Filesystem     1K-blocks  Used Available Use% Mounted on       
      /dev/sda1      479667880 73756 455158568   1% /mnt/hdd  

  `sudo chown -R bitcoin:bitcoin /mnt/hdd/`
  
* Switch to user “bitcoin”, navigate to the hard disk and create the bitcoin directory:  

  `sudo su - bitcoin`  
  `cd /mnt/hdd`  
  `mkdir bitcoin`  
  `ls -la`  
  
* Exit the bitcoin user session with the command `exit`  
***
**Swap file configuration**

Constant usage of a swap file can degrade your SD card very quickly. Therefore, we will move the swap file to the external hard disk.  

  `sudo dphys-swapfile swapoff`  
  `sudo dphys-swapfile uninstall`
    
Edit the configuration file and replace existing entries with the ones below. Save and exit.  

  `sudo nano /etc/dphys-swapfile`   
    
    CONF_SWAPFILE=/mnt/hdd/swapfile
    
    # comment or delete the CONF_SWAPSIZE line. It will then be created dynamically 
    #CONF_SWAPSIZE=

Create new swap file and enable it:

  `sudo dd if=/dev/zero of=/mnt/hdd/swapfile count=1000 bs=1MiB`  
  `sudo chmod 600 /mnt/hdd/swapfile`  
  `sudo mkswap /mnt/hdd/swapfile`  
  `sudo dphys-swapfile setup`  
  `sudo dphys-swapfile swapon`

***
**Security configurations**

The Pi will be visible from the internet and therefore needs to be secured against attacks. A firewall controls what traffic is permitted and closes possible security holes.

The line `ufw allow from 192.168.1.0/24…` below assumes that the local IP address of your Pi is something like `192.168.1.???`, the ??? being any number from 0 to 255. If your IP address is `12.34.56.78`, you must adapt this line to `ufw allow from 12.34.56.0/24…`.

```
sudo apt-get install ufw
sudo su
ufw default deny incoming
ufw default allow outgoing
ufw allow from 192.168.1.0/24 to any port 22 comment 'allow SSH from local LAN'
ufw allow proto udp from 192.168.1.0/24 port 1900 to any comment 'allow local LAN SSDP for UPnP discovery'
ufw allow 9735  comment 'allow Lightning'
ufw allow 18333 comment 'allow Bitcoin testnet'
ufw enable
systemctl enable ufw
ufw status
exit
```
Optionally, you can also install “fail2ban”, a service that cuts off any system with five failed login attempts for ten minutes.

  `sudo apt-get install fail2ban`

Additionally, to secure the SSH login, you can completely disable the password login and require an SSH key certificate. Only someone with physical possession of the private key can login.

- On your PC, (not the Pi) check for an existing private / public key pair:  
  `ls -la ~/.ssh/*.pub`  
- If files are listed, your public key should be one of the following files (by default):
  > id_dsa.pub  
 id_ecdsa.pub  
 id_ed25519.pub  
 id_rsa.pub  
 
- If one of these files exist, skip ahead to the “Let’s make sure…” bullet point below. If none of those files exist, or you get a ` No such file or directory` do the following to create a new pair:

  `ssh-keygen -t rsa -b 4096`  

  You can press Enter to accept the default file location, and optionally assign a password to your key for additional security.

* Let’s make sure that the `~/.ssh` directory exists on the Raspberry pi (Be sure to insert the IP of your Raspberry Pi in for RASPBERRY_PI_IP below):

  `ssh admin@RASPBERRY_PI_IP 'mkdir -p ~/.ssh'`

* Copy over your public key to the Raspberry Pi and set the file mode of the .ssh directory. If your public key file is something other than `id_rsa.pub`, substitute its filename below:

      cat ~/.ssh/id_rsa.pub | ssh admin@RASPBERRY_PI_IP 'cat >> ~/.ssh/authorized_keys && chmod -R 700 ~/.ssh/'

Now that our Pi has a copy of our public key, we can disable the password login.

- Log in to the Raspberry Pi as “admin” with your SSH key (you shouldn’t be prompted for admin’s password anymore).
- Edit ssh config file:  
  `sudo nano /etc/ssh/sshd_config`
- Change settings “ChallengeResponseAuthentication” and “PasswordAuthentication” to “no” (uncomment the line by removing # if necessary). Save and exit.
- Copy the SSH public key for user “root”, just in case:  

  `sudo mkdir /root/.ssh`  
  `sudo cp /home/admin/.ssh/authorized_keys /root/.ssh/`  
  `sudo chown -R root:root /root/.ssh/`  
  `sudo chmod -R 700 /root/.ssh/`  
  `sudo systemctl restart ssh`

- Exit and log in again. You can no longer log in with “pi” or “bitcoin”, only “admin” and “root” have the necessary SSH keys.

In case your RaspiBolt is swamped with internet requests (honest or malicious due to a DDoS attack), you will quickly encounter the `can't accept connection: too many open files` error. This is due to a limit on open files (representing individual tcp connections) that is set too low.

* Edit the following three files, add the additional line(s) right before the end comment, save and exit.
1. `sudo nano /etc/security/limits.conf`  

   ```
   *    soft nofile 128000  
   *    hard nofile 128000  
   root soft nofile 128000  
   root hard nofile 128000  
   ```
2. `sudo nano /etc/pam.d/common-session`

   ```
   session required pam_limits.so
   ```
3. `sudo nano /etc/pam.d/common-session-noninteractive`

   ```
   session required pam_limits.so
   ```
***
### 1.3. Installing Bitcoin Core to the Raspberry Pi

The base of the Lightning node is a fully trustless [Bitcoin Core](https://bitcoin.org/en/bitcoin-core/) node. It keeps a complete copy of the blockchain and validates all transactions and blocks. By doing all this work ourselves, nobody else needs to be trusted.

We will download the software directly from bitcoin.org and install it.

- Login as 'admin' and create a download folder:  
`mkdir /home/admin/download`  
`cd /home/admin/download`

We download the latest Bitcoin Core binaries (the application) and compare the file with the signed checksum. This is a precaution to make sure that this is an official release and not a malicious version trying to steal our money.

- Get the latest download links from [bitcoincore.org/en/download](https://bitcoincore.org/en/download) (ARM Linux 32 bit), as they change with each update. Then run the following commands (with adjusted filenames) and check the output where indicated:

  ```
  # download Bitcoin Core binary
  $ wget https://bitcoincore.org/bin/bitcoin-core-0.18.0/bitcoin-0.18.0-  arm-linux-gnueabihf.tar.gz
  $ wget https://bitcoincore.org/bin/bitcoin-core-0.18.0/SHA256SUMS.asc
  $ wget https://bitcoin.org/laanwj-releases.asc
  
  # check that the reference checksum matches the real checksum
  # (ignore the "lines are improperly formatted" warning)
  $ sha256sum --check SHA256SUMS.asc --ignore-missing
  > bitcoin-0.18.0-arm-linux-gnueabihf.tar.gz: OK
  
  # import the public key of Wladimir van der Laan, verify the signed  checksum file
  # and check the fingerprint again in case of malicious keys
  $ gpg --import ./laanwj-releases.asc
  $ gpg --refresh-keys
  $ gpg --verify SHA256SUMS.asc
  > gpg: Good signature from "Wladimir J. van der Laan ..."
  > Primary key fingerprint: 01EA 5486 DE18 A882 D4C2 6845 90C8 019E 36C2 E964
  ```

- Extract the Bitcoin Core binaries, install them and check the version.
  ```
  $ tar -xvf bitcoin-0.18.0-arm-linux-gnueabihf.tar.gz
  $ sudo install -m 0755 -o root -g root -t /usr/local/bin bitcoin-0.18.0/bin/*
  $ bitcoind --version
  > Bitcoin Core Daemon version v0.18.0
  ```  

We use the Bitcoin daemon, called “bitcoind”, that runs in the background without user interface and stores all data in the directory `/home/bitcoin/.bitcoin` (or `~/.bitcoin` for the user named 'bitcoin'). Instead of creating a real directory, we create a link that points to a directory on the external hard disk.

- Change to user 'bitcoin'  
`sudo su - bitcoin`
- Add a symbolic link that points to the external hard disk  
`ln -s /mnt/hdd/bitcoin /home/bitcoin/.bitcoin`
- Navigate to the home directory and check the symbolic link (the target must not be red). The content of this directory will actually be on the external hard disk.  
`ls -la`

![verify .bitcoin symlink](https://stadicus.github.io/RaspiBolt/images/30_show_symlink.png)

You may create a file named 'bitcoin.conf' in the directory `/home/bitcoin/.bitcoin/` to make the configuration easier, but in this guide, we will specify the options when we are running bitcoind from the terminal in order to learn more about them.
***
**Running bitcoind**

Still logged in as user 'bitcoin', let’s start bitcoind manually. Monitor the log file a few minutes to see if it works fine (it may stop at “dnsseed thread exit”, that’s ok). Exit the logfile monitoring with `Ctrl-C`, check the blockchain info and, if there are no errors, stop bitcoind again.

```
bitcoind -testnet -server -daemon -rpcuser=<yourusername> -rpcpassword=<yourpasswd> -onlynet=ipv4 -zmqpubrawblock=tcp://127.0.0.1:28332 -zmqpubrawtx=tcp://127.0.0.1:28333 -maxconnections=40 -maxuploadtarget=1000 -maxmempool=50 -maxorphantx=10 -dbcache=100
tail -f /home/bitcoin/.bitcoin/testnet3/debug.log
bitcoin-cli -rpcuser=<yourusername> -rpcpassword=<yourpasswd> getblockchaininfo
bitcoin-cli -rpcuser=<yourusername> -rpcpassword=<yourpasswd> stop
```  
> Remember to customize `<yourusername>` and `<yourpasswd>` in the commands above.  

I strongly recommend that you read about the options we've specified when running bitcoind. You can find information about them in the help message of bitcoind by running the command `bitcoind --help`.

Exit bitcoin user session with the command: `exit`
***
**Autostart bitcoind on system startup**

The system needs to run the bitcoin daemon automatically in the background, even when nobody is logged in. We use "systemd", a daemon that controls the startup process using configuration files.

* Create the configuration file in the Nano text editor and copy the following text (don't forget to replace `<yourusername>` and `<yourpasswd>`):  
`sudo nano /etc/systemd/system/bitcoind.service`

  ```
  # RaspiBolt: systemd unit for bitcoind
  # /etc/systemd/system/bitcoind.service
  
  [Unit]
  Description=Bitcoin daemon
  After=network.target
  
  [Service]
  ExecStartPre=/bin/sh -c 'sleep 30'
  ExecStart=/usr/local/bin/bitcoind -testnet -server -daemon -rpcuser=<yourusername> -rpcpassword=<yourpasswd> -onlynet=ipv4 -zmqpubrawblock=tcp://127.0.0.1:28332 -zmqpubrawtx=tcp://127.0.0.1:28333 -maxconnections=40 -maxuploadtarget=1000 -maxmempool=50 -maxorphantx=10 -dbcache=100 -pid=/home/bitcoin/.bitcoin/bitcoind.pid
  PIDFile=/home/bitcoin/.bitcoin/bitcoind.pid
  User=bitcoin
  Group=bitcoin
  Type=forking
  KillMode=process
  Restart=always
  TimeoutSec=120
  RestartSec=30
  
  [Install]
  WantedBy=multi-user.target
  ```
  
* Save and exit. Enable the configuration file.  
`sudo systemctl enable bitcoind.service`
* Restart the Pi  
`sudo shutdown -r now`
***
After rebooting, the bitcoind should start and begin to sync and validate the Bitcoin blockchain.

* Wait a bit, reconnect via SSH and login with the user “admin”.  
* Check the status of the bitcoin daemon that was started by systemd (exit with `Ctrl-C`)  
`systemctl status bitcoind.service`  
* See bitcoind in action by monitoring its log file (exit with `Ctrl-C`)  
`sudo tail -f /home/bitcoin/.bitcoin/testnet3/debug.log`  
* Use the Bitcoin Core client `bitcoin-cli` to get information about the current blockchain (you need to pass `-rpcuser` and `-rpcpassword`):  
  ```
  bitcoin-cli -testnet -rpcuser=<yourusername> -rpcpassword=<yourpasswd> getblockchaininfo
  ```

> When “bitcoind” is still starting, you may get an error message like “verifying blocks”. That’s normal, just give it a few minutes.

> Among other infos, the “verificationprogress” is shown. Once this value reaches almost 1 (0.999…), the blockchain is up-to-date and fully validated.

Now that the installation of bitcoind is complete, you can copy the validated blocks from your PC to your Pi (if you have previously chosen to validate them on your computer, at 1.2.1.) using SCP. You may want to stop the bitcoind service before doing so. Customize the following command according to your setup and run it on your PC:

    scp -r ~/.bitcoin/testnet3 admin@<rpi.local.IP>:.bitcoin/testnet3

Once the copying is completed, you can start experimenting with and learning about `bitcoin-cli`.
***
### 1.4. Installing LND to the Raspberry Pi

Now we will set up LND, the Lightning Network Daemon by [Lightning Labs](http://lightning.engineering/). You may check out their [Github repository](https://github.com/lightningnetwork/lnd/blob/master/README.md) for more information about their open-source project and Lightning in general.

> You may get help from the [LND installation guide](https://dev.lightning.community/guides/installation/) if you get stuck at any point.

* Install Go (install the latest version if 1.11 is not the latest)  
`sudo apt-get install golang-1.11-go`  

> golang-1.11-go puts binaries in `/usr/lib/go-1.11/bin`. If you want them on your PATH, you need to make that change yourself. 
> Alternatively, you can run:
> `sudo ln -s /usr/lib/go-1.11/bin/go /usr/local/bin/go`

At this point, you should set your `$GOPATH` environment variable, which represents the path to your workspace. By default, `$GOPATH` is set to `~/go`. You will also need to add `$GOPATH/bin` to your `PATH`. This ensures that your shell will be able to detect the binaries you install.

```
export GOPATH=~/go
export PATH=$PATH:$GOPATH/bin
```

It is highly recommended to place the above commands in your `.bashrc` or in a setup script so that you can avoid typing this every time you open a new terminal window.

* Install LND:
  ```
  go get -d github.com/lightningnetwork/lnd
  cd $GOPATH/src/github.com/lightningnetwork/lnd
  make && make install
  ```
* Configure LND:
  - Still as user ‘admin’, create a symbolic link to the `ip` binary located in `/bin/ip`, as it seems that LND cannot find it in some cases.  
  `sudo ln -s /bin/ip /usr/bin/ip`
  
  - Open a 'bitcoin' user session:  
  `sudo su - bitcoin`
  
  - Create the LND working directory and the corresponding symbolic link:  
  `mkdir /mnt/hdd/lnd`  
  `ln -s /mnt/hdd/lnd /home/bitcoin/.lnd`  
  `ls -la`

  > You may want to create an LND configuration file, in this guide we will not do so.

* Run LND (still as the user bitcoin):

      lnd --bitcoin.active --bitcoin.testnet --bitcoin.node=bitcoind --debuglevel=info --nat --maxpendingchannels=5 --alias=your-nickname --color=#7ACCDA

  > - The option `--nat` expects your internet router to support Universal Plug’n’Play (UPnP) and have it enabled. This allows LND to make your node reachable from outside your network by setting up port forwarding, announce your external ip address and update this information if your ip address changes. This is currently the only reliable configuration to have a routing Lightning node.  
  > 
  > - **If your router does not support UPnP**, LND will still work, but your node will be a private Lightning node for your own payments and not able to route payments for others. In this case, you need to delete the `--nat` flag in the command above, otherwise LND will not start. Another option is to pass your ip address (see [external guide](https://github.com/robclark56/RaspiBolt-Extras/blob/master/RB_extra_02.md)).
  >
  > - The `--color` can be set to any color, and the `--alias` can be set to any name of your choice. They are both publicly visible.

* SSH into the Pi from a second terminal, start 'bitcoin' user session.
* Create an LND wallet:  
`lncli --network=testnet create`

LND should start working now, you can examine its output on the first terminal window.

* Check the current state of LND:  
`lncli --network=testnet getinfo`

* Let’s stop the server for the moment and focus on our primary SSH session again.  
`lncli --network=testnet stop`  
`exit`
***
**Autostart LND**

Now, let’s set up LND to start automatically on system startup.

* Create LND systemd unit with the following content, save and exit.  
`sudo nano /etc/systemd/system/lnd.service`  

  ```
  # RaspiBolt: systemd unit for lnd
  # /etc/systemd/system/lnd.service
  
  [Unit]
  Description=LND Lightning Daemon
  Wants=bitcoind.service
  After=bitcoind.service
  
  [Service]
  ExecStart=/usr/local/bin/lnd --bitcoin.active --bitcoin.testnet --bitcoin.node=bitcoind --debuglevel=info --nat --maxpendingchannels=5 --alias=your-name(publicly-visible) --color=#7ACCDA
  
  User=bitcoin
  Group=bitcoin
  Type=simple
  KillMode=process
  LimitNOFILE=128000
  TimeoutSec=240
  Restart=always
  RestartSec=60
  
  [Install]
  WantedBy=multi-user.target
  ```

> You can assign an alias and a color to your node. Examine the `[Service]` part above.

* Enable, start and unlock LND:  
`sudo systemctl enable lnd`   
`sudo systemctl start lnd`   
`systemctl status lnd`   
`lncli --network=testnet unlock`

Now, the daemon information is no longer displayed on the command line but written into the system journal. You can monitor the LND startup progress until it caught up with the testnet blockchain. This can take around 2 hours, after that you see a lot of very fast chatter (exit with `Ctrl-C`).

`sudo journalctl -f -u lnd`
***
**Get some testnet Bitcoin**

Your Lightning node is ready now. To use it on testnet, you can get some free testnet Bitcoin from a faucet.

* Generate a new Bitcoin address to receive funds on-chain:
`lncli --network=testnet newaddress np2wkh`
* Get testnet bitcoin from [HERE](https://testnet-faucet.mempool.co). Or another testnet faucet.
* Check your LND wallet balance:  
`lncli --network=testnet walletbalance`
* Monitor your transaction (the faucet shows the TX ID) on a [Blockchain explorer](https://testnet.smartbit.com.au).
***
## 2. How to Set Up a Local Cluster of LND Nodes
### 2.1. Introduction
In this stage, we will set up a local cluster of nodes `A`, `B`, and `C`, have them talk to each other, set up channels, and route payments between one another.  
***
### 2.2. Setting Up the Cluster
I will assume the bitcoind and an LND instance have already started running. (If you have successfully completed the steps above, they should start as soon as you boot the Pi) If not, you should start them now.  

Let's say that the owner of this LND node is Alice, and let's call this node `A` for simplicity. We will run two more instances of LND's and call them `B` and `C`. To keep things as clean and separate as possible, open up a new terminal window, ensure you have `$GOPATH` set and `$GOPATH/bin` in your `PATH`, and create a new directory under `$GOPATH` called `dev` that will represent our development space. We will create separate folders to store the states of `B`, and `C`, and run all of our `lnd` nodes on different `localhost` ports.

```
# Create our development space
cd $GOPATH
mkdir dev
cd dev

# Create folders for our nodes
mkdir bob charlie
```

> The `A` node is using the default data directory.  

The directory structure of `$GOPATH` should now look like this:

```
├── bin
│   └── ...
├── dev
│   ├── bob
│   └── charlie
├── pkg
│   └── ...
├── rpc
│   └── ...
└── src
    └── ...
```

Start up the `B` node from within the `bob` directory, and the `C` node from within the `charlie` directory. Doing so will configure the `datadir` and `logdir` to be in separate locations so that there is never a conflict.

> Keep in mind that for each additional terminal window you open, you need to set `$GOPATH` and include `$GOPATH/bin` in your `PATH`, if you haven't placed the necessary commands in your `.bashrc` or in a setup script.
> 
> ``` 
> export GOPATH=~/go  
> export PATH=$PATH:$GOPATH/bin  
> ```

Run `B` and `C`:

```
# In a new terminal window
cd $GOPATH/dev/bob
bob$ lnd --rpclisten=localhost:10002 --listen=localhost:10012
--restlisten=localhost:8002 --datadir=data --logdir=log --debuglevel=info --bitcoin.testnet --bitcoin.active --bitcoin.node=bitcoind --bitcoind.rpcuser=<yourusername> --bitcoind.rpcpass=<yourpasswd> --bitcoind.zmqpubrawblock=tcp://127.0.0.1:28332 --bitcoind.zmqpubrawtx=tcp://127.0.0.1:28333

# In another terminal window
cd $GOPATH/dev/charlie
charlie$ lnd --rpclisten=localhost:10003 --listen=localhost:10013 --restlisten=localhost:8003 --datadir=data --logdir=log --debuglevel=info --bitcoin.testnet --bitcoin.active --bitcoin.node=bitcoind --bitcoind.rpcuser=<yourusername> --bitcoind.rpcpass=<yourpasswd> --bitcoind.zmqpubrawblock=tcp://127.0.0.1:28332 --bitcoind.zmqpubrawtx=tcp://127.0.0.1:28333
```

> Note that the `--bitcoind.rpcuser` and `--bitcoind.rpcpass` we are setting here should match the ones we've set when we were configuring the bitcoind.
> 
> If you omit the last 4 arguments (`--bitcoind.rpcuser`, `--bitcoind.rpcpass`, `--bitcoind.zmqpubrawblock`, `--bitcoind.zmqpubrawtx`) LND will try to read them from your `bitcoin.conf` file. If you have created such a configuration file, you can omit them.

> An RPC (**remote procedure call**) is when a computer program causes a procedure (subroutine) to execute in a different [address space](https://en.wikipedia.org/wiki/Context_switch "Context switch") (commonly on another computer on a shared network). This is a form of client–server interaction (caller is client, executor is server), typically implemented via a request–response message-passing system.
 
LND makes remote-procedure-calls to bitcoind to interact with it. And we will also use RPC to interact with the LND instances. All three of our LND instances will interact with the same bitcoind server, and we're passing the same parameters to each of them.  

However, when we want to interact with our LND nodes, we want to be able to differentiate between them. For example, we want to be able to say "open a channel to node `B` and put 1 BTC in it" to node `A` and we don't want other nodes to get confused and also open a channel to node `B`. This is the reason we are setting different `--rpclisten` ports for our LND instances.

Breaking down the components of the commands above:

- `--rpclisten`: The host:port to listen for the RPC server. This is the primary way an application will communicate with `lnd`
- `--listen`: The host:port to listen on for incoming P2P connections. This is at the networking level, and is distinct from the Lightning channel networks and the Bitcoin network itself.
- `--restlisten`: The host:port exposing a REST api for interacting with `lnd` over HTTP. For example, you can get `B`’s channel balance by making a GET request to `localhost:8002/v1/channels`. We don't need this at the moment but we should assign different network ports to each `lnd` instance so that they don't try to listen to the same port (and raise errors).
- `--datadir`: The directory that `lnd`’s data will be stored inside
- `--logdir`: The directory to log output.
- `--debuglevel`: The logging level for all subsystems. Can be set to `trace`, `debug`, `info`, `warn`, `error`, `critical`.
- `--bitcoin.testnet`: Specifies to use the `testnet`
- `--bitcoin.active`: Specifies that bitcoin is active. Can also include `--litecoin.active` to activate Litecoin.
- `--bitcoin.node=bitcoind`: Use the `bitcoind` full node to interface with the blockchain.
- `--bitcoind.rpcuser` and `--bitcoind.rpcpass`: The username and password for the `bitcoind` instance.
- `--bitcoind.zmqpubrawblock`: The address listening for ZMQ connections to deliver raw block notifications.
- `--bitcoind.zmqpubrawtx`: The address listening for ZMQ connections to deliver raw transaction notifications.
***
**Using lncli and authentication**

Now that we have our `lnd` nodes up and running, let’s interact with them! To control `lnd` we will need to use `lncli`, the command line interface.

`lnd` uses [macaroons](https://github.com/lightningnetwork/lnd/issues/20) for authentication to the RPC server. `lncli` typically looks for an `admin.macaroon` file in the LND home directory, but since we changed the location of our application data, we have to set `--macaroonpath` in the following command. To disable macaroons, pass the `--no-macaroons` flag into both `lncli` and `lnd`.

We will test our RPC connection to the node `B`. Notice that in the following command we specify the `--rpcserver` here, which corresponds to `--rpclisten=10002` that we set when starting the `lnd` node `B`.

Open up a new terminal window, set `$GOPATH` and include `$GOPATH/bin` in your `PATH` as usual. Let’s create `B`’s wallet and set a passphrase:

```
cd $GOPATH/dev/bob
bob$ lncli --rpcserver=localhost:10002 --macaroonpath=data/admin.macaroon --network=testnet create
```

You can now request some basic information as follows:

```
bob$ lncli --rpcserver=localhost:10002 --macaroonpath=data/admin.macaroon --network=testnet getinfo
```

`lncli` just made an RPC call to the `lnd` node `B`. This is a good way to test if your nodes are up and running and `lncli` is functioning properly. Note that in future sessions you may need to call `lncli unlock` (with the necessary arguments) to unlock the node with the password you just set.

Open up a new terminal window and do the same for the node `C`.

```
cd $GOPATH/dev/charlie
charlie$ lncli --rpcserver=localhost:10003 --macaroonpath=data/admin.macaroon --network=testnet create
```

> Notice that the `--rpcserver` parameter we're passing above corresponds to `--rpclisten=10003` that we set when starting the `lnd` node `C`.

If you haven't already unlocked (we've created one previously at section 1.4.) the node `A`'s wallet, this is how you do it:

```
lncli --network=testnet unlock
```

> Notice that we haven't passed the arguments `--rpcserver` and `--macaroonpath`. This is because our LND node `A` is using the default settings and therefore `lncli` already knows the correct port to send messages to for the RPC calls, and the correct macaroon path for authenticating the RPC connection.

***
**Setting aliases**

To avoid typing the `--rpcserver=localhost:1000X`, `--macaroonpath` and `--network` flags every time we want to interact with the nodes `B` and `C`, we can set some aliases. Add the following lines to your `.bashrc`:

```
alias lnclib="lncli --rpcserver=localhost:10002 --macaroonpath=data/admin.macaroon --network=testnet"
alias lnclic="lncli --rpcserver=localhost:10003 --macaroonpath=data/admin.macaroon --network=testnet"
```

To make sure this was applied to your current terminal windows, rerun your `.bashrc` file:

```
bob$ source ~/.bashrc
charlie$ source ~/.bashrc
```

For simplicity, the rest of the tutorial will assume that this step was completed.
***
### 2.3. Experimenting with lncli
#### 2.3.1. Setting Up Bitcoin Addresses and Getting Some Testnet Bitcoin

We need to create addresses and transfer some testnet Bitcoin to them from a faucet, just like we did for the node `A` at the last part of the section 1.4.


> Generate new Bitcoin addresses to receive funds on-chain:
```
# From the terminal window which is in $GOPATH/dev/bob
bob$ lnclib newaddress np2wkh
```
```
# From the terminal window which is in $GOPATH/dev/charlie
charlie$ lnclic newaddress np2wkh
```
> Get testnet bitcoin from [HERE](https://testnet-faucet.mempool.co). Or another testnet faucet.

> Check your LND wallet balance:  
```
bob$ lnclib walletbalance
```
```
charlie$ lnclic walletbalance
```
***
#### 2.3.2. Creating the P2P Network

Now that all three nodes are up and running and have some testnet Bitcoin, we can start connecting them to each other.

* Connect `A` to `B`:

```
# Get B's identity pubkey:
bob$ lnclib getinfo
{
--->"identity_pubkey": <B_PUBKEY>,
    "alias": "",
    "num_pending_channels": 0,
    ...
    ...
```
```
# Connect A and B together
$ lncli -n testnet connect <B_PUBKEY>@localhost:10012
{

}
```

> Notice that `localhost:10012` corresponds to the `--listen=localhost:10012` flag we set when starting the `lnd` node `B`. (not `--rpclisten`)

* Check that `A` and `B` are now aware of each other:

```
# Check that A has added B as a peer:
$ lncli -n testnet listpeers
{
    "peers": [
        {
            "pub_key": <B_PUBKEY>,
            "address": "127.0.0.1:10012",
            "bytes_sent": "7",
            "bytes_recv": "7",
            "sat_sent": "0",
            "sat_recv": "0",
            "inbound": false,
            "ping_time": "0"
        }
    ]
}

# Check that B has added A as a peer:
bob$ lnclib listpeers
{
    "peers": [
        {
            "pub_key": <A_PUBKEY>,
            "address": "127.0.0.1:9735",
            "bytes_sent": "318",
            "bytes_recv": "318",
            "sat_sent": "0",
            "sat_recv": "0",
            "inbound": true,
            "ping_time": "5788"
        }
    ]
}
```
* Finish up the P2P network by connecting `C` to `B`:
```
charlie$ lnclic connect <B_PUBKEY>@localhost:10012
```
***
### 2.3.3. Opening Channels and Sending Payments

Before we can send payments, we will need to set up payment channels from `A` to `B`, and `B` to `C`.

* First, let’s open the `A`<–>`B` channel.
  ```
  lncli -n testnet openchannel --node_key=<B_PUBKEY> --local_amt=50000
  ```
  > `--local_amt` specifies the amount of money that `A` will commit to the channel. To see the full list of options, you can try `lncli openchannel --help`.
  > 
  > Unlike the connect command, this time we are passing `B`'s public key without its address. This is because we can only open channels to our peers (nodes we have connected to) and therefore LND already knows their addresses.
  > 
  > Notice the `-n testnet` argument. It is the shorthand of the `--network=testnet`.

* Let's open the `B`<->`C` channel.  
  ```
  bob$ lnclib openchannel --node_key=<C_PUBKEY> --local_amt=50000
  ```  
    > Notice that we didn't pass the `-n testnet` argument this time as we are using the alias `lnclib` which includes the required flags.  
    
Now we need to wait for a while so that the transactions which announce the channels are confirmed.  

* Wait for some time. You can examine the output of one of the LND instances to see when a new block is mined.  

  > If we were running on simnet instead of the testnet, we could manually mine blocks without waiting.

* Check that `A`<–>`B` channel was created:

```
lncli -n testnet listchannels
{
    "channels": [
        {
            "active": true,
            "remote_pubkey": <B_PUBKEY>,
            "channel_point": "*****************************",
            "chan_id": "*******************",
            "capacity": "50000",
            ...
            ...
```

* Check that `B`<–>`C` channel was created:

```
bob$ lnclib listchannels
{
    "channels": [
        {
            "active": true,
            "remote_pubkey": <C_PUBKEY>,
            "channel_point": "*****************************",
            "chan_id": "*******************",
            "capacity": "50000",
            ...
            ...
```
***
Now that we have opened channels, we can try sending payments. Let's send a payment from `A` to `C`.

* First, `C` will need to generate an invoice:

```
charlie$ lnclic addinvoice --amt=1000
{
        "r_hash": "<a_random_rhash_value>",
        "pay_req": "<encoded_invoice>",
        "add_index": 1
}

```

* Then, `A` needs to accept the payment:

```
$ lncli -n testnet sendpayment --pay_req=<encoded_invoice>
{
	"payment_error": "",
	"payment_preimage": "*****************************************bf26cc064904729a21e28",
	"payment_route": {
		"total_time_lock": 650,
		"total_amt": 1000,
		"hops": [
			{
				"chan_id": ***********2512,
				"chan_capacity": 50000,
				"amt_to_forward": 1000,
                "expiry": 650,
                "amt_to_forward_msat": 1000000
			}
		],
		"total_amt_msat": 1000000
	}
}

# Check that A's channel balance was decremented accordingly:
$ lncli -n testnet listchannels

# Check that C's channel was credited with the payment amount:
charlie$ lnclic listchannels
```
***
#### 2.3.4. Closing Channels
For practice, let’s try closing a channel.
```
bob$ lnclib listchannels
{
    "channels": [
        {
            "active": true,
            "remote_pubkey": "*******************************************9e6e8e5e0fc7d429b38",
       ---->"channel_point": "*************************504e68d0991f0276adff94c6ba91c7f6cd4275:0",
            "chan_id": "1337********4411",
            "capacity": "50000",
            "local_balance": "49000",
            "remote_balance": "1000",
            "unsettled_balance": "0",
            "total_satoshis_sent": "1000",
            "total_satoshis_received": "0",
            "num_updates": "2"
        }
    ]
}
```

The Channel point consists of two numbers separated by a colon, which uniquely identifies the channel. The first number is `funding_txid` and the second number is `output_index`.

* Close the `B`<-->`C` channel from `B`'s side.

```
bob$ lnclib closechannel --funding_txid=<funding_txid> --output_index=<output_index>
```
* Wait for a while for the channel to close.
* Check that `B`'s on-chain balance was credited by his settled amount in the channel.

```
bob$ lnclib walletbalance
```

***
#### 2.3.5. Connecting to the Network and Shopping on the Internet

Let's connect our node `A` to other nodes on the testnet network and try purchasing some virtual coffees on the internet.

* Find a node from [this lightning node explorer](https://explorer.acinq.co/). You may pick the one you like its 'alias', or some random strongly connected node.
* Connect to a remote node and open a channel to it the same way we did locally. The address of the node you've selected will be visible on the upper right corner of the site.
* You may connect and open channel to more than a single remote node.
* You may try finding your own node on the map.

***
Now that our node is connected to the outer network, we can try making a purchase over the lightning network.

* Go to [this site](https://starblocks.acinq.co/) and add some coffees to your cart.
* Click 'checkout' to see the generated invoice.
* Pay the invoice with the same command we've previously used, copy the encoded invoice string from the site and pass it as an argument.
```
$ lncli -n testnet sendpayment --pay_req=<encoded_invoice>
{
	"payment_error": "",
	"payment_preimage": "*****************************************bf26cc064904729a21e28",
	"payment_route": {
		...
		...
```
* Enjoy your first Lightning purchase.
***
#### 2.3.6. Receiving Payments

Now that we can send payments over the lightning network, let's try receiving a payment.

* Download the "Eclair Mobile Testnet" app from the app store.
* Create a wallet on the app, send test Bitcoins to it from a faucet.
* Connect to a node from the app and open a channel to it. You may try connecting to a random node or an ACINQ node. Connecting and opening a channel is pretty simple on the app.
* Try making a purchase from [Starblocks](https://starblocks.acinq.co/) again to see that it works. This time you can scan the QR code on the checkout page.
* From your Lightning node on the Pi, generate an invoice for a small amount of payment. Make sure that you have spent more money over the Lightning network than the amount you're requesting. Otherwise you wouldn't have enough inbound capacity on your channels to receive the payment.
* Use [this site](https://www.qrcode-monkey.com/) to convert your invoice text to QR code. This way you can easily scan it with your phone.
* Scan the QR code to pay the invoice.
***
**Problems**

I couldn't successfully receive a payment to the node running on my Pi, despite having enough inbound capacity. The Eclair app says "Couldn't find a route".

The Eclair app has a setting that prevents making Lightning payments if the transaction fee would be too high. Switching this option off didn't work for me.

Some research reveals that my ISP is using Carrier-Grade NAT. Which means that my router is connected to a "local" network that share the same public IP address, i.e. my router is behind another router. This is a problem, since when a remote computer wants to send a message to my public address port 9735, the ISP's router needs to know that I am the one who expects that message. But my router's "local" IP is dynamically assigned and there is no way to configure port forwarding on the ISP's router.
***
## 3. How to Set Up a VPN Server on an Amazon EC2 Instance

### 3.1. Introduction
Normally, to solve the problem we are experiencing right now, we would buy a static public IP from our ISP. But, in order to gain some experience on networking, server management and AWS, I've decided to launch an EC2 instance, set it up as a VPN server and forward all my Pi's internet traffic through it. This way, we will have a static IP from Amazon, and we can configure port forwarding settings on the VPN as we like.
***
### 3.2. Launching an EC2 instance

* Go to https://aws.amazon.com/
* Create an AWS account and get verified.
* Launch an EC2 instance using the web interface.

> I have preferred an Ubuntu machine, and this document will assume the use of Ubuntu.

**Configuring the security group of our EC2 instance**

We need to configure the security group of our EC2 instance so that we allow the access to necessary ports.

* Log in to Amazon EC2 Management Console.
* Find and click on your instance on the instances tab.
* Below, on the description tab, find the security group your instance belongs to and click on it.
* On the inbound tab, click "Edit" to edit the inbound rules.
* Allow:
  * Port 22 for SSH,
  * Port 18333 for the Bitcoin testnet,
  * Port 9735 for the Lightning network,
  * Port 1900 for UPnP,
  * Port 1194 for OpenVPN.
* Save the configuration.

> I have also allowed all ICMP traffic to be able to ping the server while testing.
***
**Allocating an elastic IP and associating it with your EC2 instance**
* On the EC2 Dashboard, head over to "Elastic IPs" tab.
* Allocate a new address and associate this address with your EC2 instance.

> This elastic IP will be your EC2 instance's public IP, and it will eventually be your Lightning Node's public IP. Take a note of this address because you're going to need it.

***
### 3.3. Setting up OpenVPN

* SSH into your EC2 instance.
* Note your EC2 instance's public IP. (the elastic IP)
> To test that your instance's public IP is indeed the elastic IP associated to it, you may try running a command like: 
> `host myip.opendns.com resolver1.opendns.com`
> Or you may install a terminal web browser like ELinks or Lynx and search for "what is my ip" on google.com
* Download openvpn-install.sh script:  
  `wget https://git.io/vpn -O openvpn-install.sh`  
* Run the script:  
  `sudo bash openvpn-install.sh`  
* When prompted for an IP address, type your instance's public IP.
* When prompted for a port, type 1194.
***
### 3.4. Connecting the client (Raspberry Pi)

* SSH into your Pi.
* Transfer the created `.ovpn` file to your Pi via SCP.
> For example:  
> `scp ubuntu@<elasticIP>:~/<name>.ovpn .`  

* Install OpenVPN:  
 `sudo apt install openvpn`
* Copy the `.ovpn` file like this:  
  `sudo cp <name>.ovpn /etc/openvpn/client.conf`
* Test connectivity:  
`sudo openvpn --client --config /etc/openvpn/client.conf`
* Your Pi will automatically connect when it restarts. Use the following commands to start, stop and restart the OpenVPN service when necessary:  
  `sudo systemctl start openvpn@client`  
  `sudo systemctl stop openvpn@client`  
  `sudo systemctl restart openvpn@client`  

> You can use the same commands on the EC2 instance to stop and start the VPN server. Just type "server" instead of "client" like this:  
> `sudo systemctl start openvpn@server`

* Test your connectivity to the server:  
  * Ping the OpenVPN server gateway:  
    `ping 10.8.0.1`
  * See the routing setup:  
    `ip route`
  * Make sure that your public IP is indeed the elastic IP associated to your EC2 instance:  
    `dig TXT +short o-o.myaddr.l.google.com @ns1.google.com`

***
### 3.5. Trying again to receive payments over the Lightning network

Now if you run the command `lncli -n testnet getinfo`, you should see your node's URI info in the following format (restart lnd if necessary):

    <pubkey>@<publicIP>:<port>

> While starting lnd, you may need to include the argument `--externalip=<publicIP>` on the command. If you can't see your node's URI with the "getinfo" command, try running lnd this way.

I've tried again to receive payments to my node over the Lightning network as we did at section `2.3.6.` and succeeded to do so. Right now, my node is capable of receiving payments. If yours isn't, make sure you have set up the security group on the AWS correctly and go over the firewall rules of your setup.

***
### A. References
* https://dev.lightning.community/tutorial/
* https://stadicus.github.io/RaspiBolt/
* https://dev.lightning.community/guides/installation/
* https://en.wikipedia.org/wiki/Remote_procedure_call
* https://openvpn.net/quick-start-guide/
* https://community.openvpn.net/openvpn/wiki/HOWTO
* https://www.cyberciti.biz/faq/howto-setup-openvpn-server-on-ubuntu-linux-14-04-or-16-04-lts/
* https://medium.com/coinmonks/bitcoin-lightning-network-run-your-node-at-home-for-fun-and-no-profit-da5b61be2ba9


> Written with [StackEdit](https://stackedit.io/).
