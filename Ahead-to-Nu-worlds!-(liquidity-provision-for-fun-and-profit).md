Hello.  
  
My name is Sam, I post as woolly_sammoth on the [NuBits forum](https://discuss.nubits.com). I'd like to make you aware of the possibility to make some profit from Liquidity Provision in the Nu network.  
This opportunity exists through liquidity pools that pay compensation for funds provided by you. The pools operate in a totally trust-less manner meaning that you stay in total control of your funds 100% of the time and can dip in and out as you see fit.

To explain how this works it's probably useful to give some insight into Nu and what we are trying to achieve there.  
Nu is a [DAO](http://en.wikipedia.org/wiki/Decentralized_Autonomous_Organization) (Decentralized Autonomous Organisation) whose aim is to provide a stable crypto currency in the form of NuBits. NuBits are pegged to the US Dollar such that 1 NBT = $1.   
Nu and NuBits were launched in September 2014 as a vision of Jordan Lee and the Nu team (most recently active with the proposal to develop the [Blocks and Chains Decentralized Exchange](https://bitcointalk.org/index.php?topic=1033773.0)). Since that time, NuBits have done a remarkable job at keeping their [stable value](http://coinmarketcap.com/currencies/nubits/).  
There are several mechanisms by which the stable value is secured but perhaps the most important is the provision of liquidity to the market through the crypto exchanges that support NuBits. The provided liquidity is used to set up large buy and sell walls that ensure that NuBits are always bought and sold at $1 (in reality there is a small spread (~0.2%) to take exchange fees into account).  
The provision of liquidity is handled by 'Custodians' who are elected by Nu to erect the buy and sell walls. Until recently, becoming a Custodian was fairly hard. It requires the trust of the Nu community to become elected and access to a fairly large amount of funds to provide as liquidity. Custodians are rewarded for all this through grants of NuBits.  
  
Recent software developments mean that it is now much easier for anyone to become a Liquidity Providing Custodian (LPC) without having to become elected and with any amount of funds they see fit. This is possible through liquidity pools.  
These pools allow anyone to share in the compensation available for providing liquidity for Nu by simply running an open source application on their computer and allowing it to place orders on Nu supporting exchanges on their behalf. The software uses the exchange trade API to place orders and then sends a cryptographically signed confirmation of the order to a central server which validates the order on the exchange and rewards the user accordingly.  
The beauty of this design is that the user remains in complete control of their funds at all times. It is available on their exchange account for trade or withdrawal whenever they choose. The central server has absolutely no access to the user funds in any way whatsoever.  
  
To add to the gamifaction of the process, users who provide liquidity are in competition with each other. The pool server sets a target of the liquidity it aims to provide on each exchange and a maximum daily rate of return. Users connecting to the server are able to specify a minimum rate of return that they are willing to accept for their liquidity provision. If the target isn't filled, everyone is rewarded at the maximum rate as specified by the server. Once the target is reached however, those users who have specified a lower acceptable rate will be rewarded with the servers maximum rate first. Those users who have a higher acceptable rate set will be rewarded by the server at a lower rate or not at all depending on the number of active users and the amount of liquidity that is being provided over the target.  
More information on the maths involved in this process are available in the discussion thread [here](https://discuss.nubits.com/t/trust-less-liquidity-pool/1686/208).

There is currently one liquidity pool in full operation. It is run by [me](https://discuss.nubits.com/users/woolly_sammoth/activity) and [Willy](https://discuss.nubits.com/users/willy/activity) on [nupool.net](https://nupool.net). There are other pools being lined up but for those who want to get involved now, NuPool is the pool to choose.

<img src=https://nupool.net/data/_uploaded/image/0jsZCU8.jpg width=200>

NuPool is currently operating on [Bittrex](http://bittrex.comMarket/?MarketName=BTC-NBT) and [Poloniex](https://www.poloniex.com/exchange#btc_nbt) with a liquidity target of **35,000** NBT on each exchange, split equally between buy and sell walls on the NBT/BTC pair.   
The compensation available through NuPool is **0.3%** per day, a total return of **9%** for the 30 days of the operation.  
  
If you want to get involved and start benefiting, you will need to download the pool software from [github](https://github.com/inuitwallet/nu-pool) (available as a zip release [here](https://github.com/inuitwallet/nu-pool/releases/latest)).  
The setup is straightforward and is detailed on the [NuPool site](http://nupool.net) under the 'Getting Started' menu on the left. The basic procedure is to create API keys for the exchange(s) you choose to provide liquidity to and fund your exchange account with NuBits and/or Bitcoin. Provide the details required in the pool.conf file, set your minimum acceptable rates and start the client. The orders will be placed on the exchange and your account will start accruing credits.  
The server pays out every 24 hours as long as you have at least 1 NBT balance. All payouts are in NBT so an [NBT wallet](https://nubits.com/download) is a must.  
The pool software itself doesn't need any specialised hardware and will run quite happily on a Raspberry Pi or similar small board computer.  
  
To make things easier and to help keep an eye on your pool account, I have created a desktop application called Plunge. This interacts with the central server to display your pool statistics. You can even configure and run the pool client from Plunge to avoid having to use config files and the command line.  
Plunge is available on [github](https://github.com/inuitwallet/plunge/releases/tag/0.5) and comes provided with a Windows installer. (Plunge requires the latest version of [Kivy](http://kivy.org/#download)).  
There is also an Android version of Plunge that just allows for monitoring of pool statistics, available [here](https://github.com/inuitwallet/plunge_android/releases/latest).  
More information on installing, running and configuring Plunge can be found on the [forum thread](https://discuss.nubits.com/t/tllp-plunge-gui-beta/2006)
  
  
It needs to be mentioned that although the pool software is trust-less and the user remains in total control of their funds at all times, there are risks involved in liquidity provision.  

* All the software is considered Beta and is under active development. We have already had a successful run of liquidity provision using this software, where it was providing ~20,000 NBT of liquidity to market, with no issues. The Beta flag needs to be mentioned and considered by anyone thinking about joining a pool.
* Although funds are under the control of the user, they are held on an exchange. This introduces the risk of an Exchange default which cannot be mitigated by the pool software.
* Operating on the NBT/BTC pairs means that users are subject to a hedging risk as traders move their funds into and out of NuBits to avoid volatile Bitcoin prices. 
* PLEASE BE AWARE THAT AUTOMATED TRADING WITH THIS SOFTWARE MAY BE RISKY, ADDICTIVE, UNETHICAL OR ILLEGAL. ITS MISUSE MAY ALSO CAUSE FINANCIAL LOSS. NONE OF THE AUTHORS, CONTRIBUTORS, ADMINISTRATORS, OR ANYONE ELSE CONNECTED WITH NUBITS, IN ANY WAY WHATSOEVER, CAN BE RESPONSIBLE FOR THE USE YOU MAKE OF THIS SOFTWARE

These risks are fairly small but need to be mentioned. The return rate offered by NuPool is enough to cover these and more.  
  
I hope that this post has interested you enough to find out more about the possibilities offered by NuPool and the other Trust-less Liquidity Pool soon to be available through Nu.  
  
See you all in the pool (the water's lovely!)