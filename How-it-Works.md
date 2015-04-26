* <a href="#steps">Step Process</a>
* <a href="#flow">Flow Chart</a>
* <a href="#transaction">Transaction Walk Through</a>
* <a href="#video">YouTube Video of the device in action</a>
* <a href="#transfer">Securing Your Coins</a>

<a name='step'/>
## The simple 4 step process 

1. Obtain the current value of feathercoin
1. Tell the device the transaction value
1. Present a payment QRCode for the customer to scan
1. Display confirms for the transaction

<a name='flow'/>
## Flow Chart

The following diagram shows the orignal flow diagram draw for processing a transaction using featherPay

[[images/flow.png]]

<a name='transaction'/>
## Transaction Walk Through

The payment terminal constantly displays a simple start screen advertising the fact that feathercoin is accepted by the merchant

[[images/home_screen.png]]

When the merchant taps the screen, the terminal moves onto the second screen displaying the current value of 1 FTC and the ability to input the transaction amount in the local FIAT currency

[[images/panel_2.png]]

Tapping the “Process” button moves the terminal on to the 3rd screen creating a unique wallet address and a corresponding QR Code for the transaction ready to be scanned by the customer using the wallet application on their mobile phone. Also displayed is the total number of FTC required for the current transaction. Tapping “Cancel” causes the terminal to terminate the transaction and return to “feathercoin ACCEPTED HERE” screen

[[images/panel_3.png]]

Once the QR Code has been scanned, tapping the “Confirm” button displays the final screen in the sequence which allows the merchant to check on the confirmed status of the transaction from the blockchain. Again tapping “Cancel” causes the terminal to terminate the transaction and return to “feathercoin ACCEPTED HERE” screen

[[images/panel_4.png]]

The “New Transaction” button simply stops the background confirm checking process and returns the terminal to the “feathercoin ACCEPTED HERE” screen, ready to start the process again for the next customer.


<a name='video'/>
## YouTube Video of the device in action

Heres a the 1st demo video of the device, I will add a couple more when I get a little time

https://www.youtube.com/watch?v=kxIsRDkwNtc

<a name='transfer'/>
## Securing Your Coins

The device contains an unencrypted wallet, whislt we have not configured the wallet to accept RPC calls i.e. `server=1` is not set in the `feathercoin.conf` file it is still advised that you transfer coins off the device to a more secure wallet on a regular bases

A cron job is used to call `transfer.py` on a regular basies to transfer any funds on the device to the forwarding wallet address configured in `config.py` as part of the [Configuration](https://github.com/uncle-muddy/featherPay/wiki/Configuration) 

```python
# This file is part of featherPay.
# Copyright (c) 2015 Rob Toft
#
#Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"),
#to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense,
#and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
#
#The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
#
#THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
#MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
#CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE
#OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
import utility
from utility import get_balance
import config
import subprocess

balance = utility.get_balance()
print balance

if balance > 10:
    transfer_amount = (float(balance)) - (float(config.minerfee))
    print transfer_amount
    subprocess.check_output("feathercoind sendtoaddress %s %s" % (config.forwardaddress, transfer_amount), shell=True)
else:
    print 'balance below 10ftc'
```
