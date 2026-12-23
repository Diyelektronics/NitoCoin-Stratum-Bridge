# DIY EleKtronics NitoCoin Stratum Bridge

## Windows Installation Guide

Version: v1.0.0-beta

This guide explains how to install, configure, and operate the DIY EleKtronics NitoCoin Stratum Bridge on a Windows computer for local solo mining.

---

## Step 1 - System Requirements

- Windows 10 or Windows 11

- Python 3.10 or newer

- Git for Windows

- NitoCoin Core

- Compatible SHA-256 mining hardware

- Sufficient storage for the NitoCoin blockchain

- Reliable internet connection

- Local network access for your mining hardware

A dedicated mining computer is recommended but not required.

---

## Step 2 - Install Python

Download Python from:

https://www.python.org/downloads/

During installation, select:

Add Python to PATH

After installation, open PowerShell and verify Python:

```powershell

python --version

```

Verify pip:

```powershell

python -m pip --version

```

---

## Step 3 - Install Git

Download Git for Windows from:

https://git-scm.com/download/win

Install Git using the recommended installation options.

Open a new PowerShell window and verify Git:

```powershell

git --version

```

---

## Step 4 - Install NitoCoin Core

Download NitoCoin Core from the official NitoCoin project.

Install or extract the software into a suitable location on your computer.

Start NitoCoin Core and allow the blockchain to synchronize completely.

Depending on your computer, storage device, internet connection, and available peers, synchronization may take considerable time.

Open the NitoCoin Core RPC console and enter:

```text

getblockchaininfo

```

Verify that:

- The chain is main.

- Blocks and headers are equal or nearly equal.

- initialblockdownload is false.

- Verification progress is close to 1.

Do not begin mining until the node is synchronized.

---

## Step 5 - Create a NitoCoin Receiving Address

Open your NitoCoin Core wallet.

Create a new legacy receiving address for your mining rewards.

You may label the address:

DIY-Mining

Copy the receiving address and save it somewhere convenient.

Verify the address using the NitoCoin Core RPC console:

```text

validateaddress YOUR_NITOCOIN_ADDRESS

```

Replace YOUR_NITOCOIN_ADDRESS with your actual receiving address.

The result should include:

```text

"isvalid": true

```

Legacy P2PKH receiving addresses are recommended for this beta release.

Back up your wallet before proceeding.

Never share your wallet private keys or recovery information.

---

## Step 6 - Configure NitoCoin Core RPC

Locate your active NitoCoin Core data directory.

Check the following possible default data directory, but confirm the active location in debug.log:

```text

%APPDATA%\Nito

```

If you selected a custom blockchain data directory, use that directory instead.

Confirm the active data directory before editing any configuration files.

Locate or create:

```text

nito.conf

```

Make sure Windows does not save the file as nito.conf.txt.

Add the following configuration:

```ini

server=1

rpcuser=YOUR_RPC_USERNAME

rpcpassword=YOUR_RPC_PASSWORD

rpcport=8336

rpcbind=127.0.0.1

rpcallowip=127.0.0.1

```

Replace the example username and password with your own credentials.

Use a strong, unique RPC password.

Do not remove unrelated settings from an existing configuration file.

Save the file.

Completely close and restart NitoCoin Core.

Allow the node to synchronize.

Open PowerShell and test the RPC port:

```powershell

Test-NetConnection 127.0.0.1 -Port 8336

```

The result should include:

```text

TcpTestSucceeded : True

```

This confirms that the RPC port is reachable. It does not verify your RPC credentials.

IMPORTANT:

Never expose RPC port 8336 to the internet or your local network. The Stratum bridge communicates with NitoCoin Core locally.

---

## Step 7 - Download the Stratum Bridge

Open PowerShell.

Navigate to the drive where you want to install the bridge.

For example:

```powershell

Set-Location C:\

```

Clone the repository:

```powershell

git clone https://github.com/Diyelektronics/NitoCoin-Stratum-Bridge.git

```

Enter the installation directory:

```powershell

Set-Location .\NitoCoin-Stratum-Bridge

```

Verify the downloaded files:

```powershell

Get-ChildItem

```

The repository should contain:

- bitcoin_utils.py

- job_manager.py

- stratum_server.py

- requirements.txt

- pool.conf.example

- README.md

- INSTALL-WINDOWS.md

- TROUBLESHOOTING.md

- LICENSE

Install the listed Python requirements:

```powershell

python -m pip install -r requirements.txt

```

Verify the Python source files:

```powershell

python -m py_compile bitcoin_utils.py job_manager.py stratum_server.py

```

If PowerShell returns to the command prompt without errors, the syntax check passed.

---

## Step 8 - Configure the Stratum Bridge

Create your personal configuration file:

```powershell

Copy-Item pool.conf.example pool.conf

```

Open the configuration file:

```powershell

notepad .\pool.conf

```

Locate the RPC configuration:

```json

"btcd": [

&#x20;   {

&#x20;       "url": "127.0.0.1:8336",

&#x20;       "auth": "rpcuser",

&#x20;       "pass": "rpcpassword",

&#x20;       "notify": true

&#x20;   }

]

```

Replace rpcuser and rpcpassword with the credentials you entered into nito.conf.

Locate:

```json

"btcaddress": "YOUR_NITOCOIN_ADDRESS_HERE"

```

Replace the example address with your own NitoCoin receiving address.

Despite the configuration field being named btcaddress, you must enter a valid NitoCoin receiving address.

Next, determine the local IP address of your mining computer.

Open PowerShell and enter:

```powershell

ipconfig

```

Locate the IPv4 address of your active network adapter.

For example:

```text

192.168.1.100

```

This is an example only. Your IP address will be different.

Locate the serverurl setting in pool.conf:

```json

"serverurl": [

&#x20;   "127.0.0.1:3336"

]

```

Replace the localhost address with your computer's actual local IPv4 address.

Example:

```json

"serverurl": [

&#x20;   "192.168.1.100:3336"

]

```

This allows compatible mining hardware on your local network to connect to the bridge.

Leave the remaining settings at their defaults for initial testing.

Default settings include:

- Minimum difficulty: 1000

- Starting difficulty: 1000

- Stratum port: 3336

- RPC port: 8336

- Donation: 0%

- ZMQ: Disabled

Save and close Notepad.

Validate the JSON configuration without displaying your credentials:

```powershell

python -m json.tool pool.conf > $null

```

If no errors appear, the JSON syntax is valid.

Never upload or publish your personal pool.conf file.

---

## Step 9 - Configure Windows Firewall

Mining devices must be permitted to connect to TCP port 3336.

Determine the local IP address of your mining device.

Open PowerShell as Administrator.

The following example permits a single authorized mining device with the IP address 192.168.1.50.

```powershell

New-NetFirewallRule -DisplayName "NitoCoin Stratum - Authorized Miner" -Direction Inbound -Protocol TCP -LocalPort 3336 -RemoteAddress 192.168.1.50 -Action Allow -Profile Private

```

Replace 192.168.1.50 with the actual IP address of your mining device.

Repeat this procedure for additional mining devices, using a unique firewall rule name for each device.

Verify the firewall rule:

```powershell

Get-NetFirewallRule -DisplayName "NitoCoin Stratum - Authorized Miner"

```

Make sure your trusted local network uses the Windows Private network profile.

Do not disable Windows Firewall.

Do not forward port 3336 or port 8336 through your internet router.

A DHCP reservation for your mining computer and mining devices is recommended to prevent their IP addresses from changing.

---

## Step 10 - Start the Stratum Bridge

Make sure NitoCoin Core is running and fully synchronized.

Open File Explorer.

Navigate to your NitoCoin Stratum Bridge installation folder.

Click the File Explorer address bar.

Type:

```text

powershell

```

Press Enter.

PowerShell should open directly inside the Stratum Bridge installation folder.

Start the bridge:

```powershell

python stratum_server.py pool.conf

```

The bridge should connect to NitoCoin Core and obtain an initial mining job.

Example console output:

```text

New job

Initial job

Stratum listening on 192.168.1.100:3336

```

Your IP address, block height, difficulty, and job numbers will be different.

Leave the PowerShell window open while mining.

Closing this window will stop the Stratum bridge.

---

## Step 11 - Configure Your Mining Hardware

Open the configuration interface for your mining device.

Enter the following information:

Stratum server:

```text

192.168.1.100

```

Port:

```text

3336

```

If your miner requires a complete Stratum URL, use:

```text

stratum+tcp://192.168.1.100:3336

```

Replace the example IP address with the actual IP address of your Stratum Bridge computer.

Username or worker:

```text

YOUR_NITOCOIN_ADDRESS.Bitaxe01

```

Password:

```text

x

```

Replace YOUR_NITOCOIN_ADDRESS with your actual NitoCoin receiving address.

You may use a different worker name for each mining device.

The actual mining reward destination is determined by the btcaddress setting in pool.conf.

Save the miner configuration and restart the mining device if necessary.

The default share difficulty of 1000 is intended for ASIC mining hardware such as the Bitaxe.

ESP32 mining hardware may require substantially lower share difficulty settings and has not been verified for this beta release.

---

## Step 12 - Verify Mining and Accepted Shares

Return to the PowerShell window running the Stratum bridge.

You should begin seeing miner connections and submitted shares.

Example:

```text

[INFO] connected

[INFO] share ok

[INFO] New job

```

A share ok message indicates that the miner submitted a share accepted by the Stratum bridge.

An accepted share does not mean that a NitoCoin block has been solved.

When a share satisfies the network block target, the bridge will attempt to submit the solved block to NitoCoin Core.

Look for messages such as:

```text

BLOCK SOLVED!

Block accepted by bitcoind!

```

The term bitcoind in the console is inherited from the original bridge software and refers to the connected NitoCoin Core node in this implementation.

Verify any mining rewards directly in your NitoCoin Core wallet.

Mining rewards may require additional confirmations before they become spendable.

Solo mining is based on probability. There is no guaranteed time for finding a block.

The Stratum bridge also maintains a log file:

```text

logs\stratum.log

```

To monitor the log from a separate PowerShell window opened in the bridge directory:

```powershell

Get-Content .\logs\stratum.log -Tail 20 -Wait

```

Press Ctrl+C to stop monitoring the log.

---

## Step 13 - Restart the Stratum Bridge After a Complete Computer Shutdown

After restarting your computer, you do not need to reinstall Python, Git, NitoCoin Core, or the Stratum bridge.

Your existing pool.conf configuration is saved in the installation folder.

Follow these steps whenever your computer has been completely shut down or restarted.

### 13.1 - Start NitoCoin Core

Open your NitoCoin Core application using your normal desktop shortcut or executable.

If you use a custom blockchain data directory, make sure NitoCoin Core starts using that same directory.

Allow NitoCoin Core to load and synchronize with the network.

### 13.2 - Verify Synchronization

Open the NitoCoin Core RPC console.

Enter:

```text

getblockchaininfo

```

Verify that the node is synchronized and initialblockdownload is false.

### 13.3 - Open the Stratum Bridge Folder

Open Windows File Explorer.

Navigate to the folder where you originally installed the DIY EleKtronics NitoCoin Stratum Bridge.

For example:

```text

C:\NitoCoin-Stratum-Bridge

```

Your installation location may be different.

### 13.4 - Open PowerShell

Click the address bar at the top of File Explorer.

Delete the existing folder path and type:

```text

powershell

```

Press Enter.

A PowerShell window will open directly inside the Stratum Bridge installation folder.

### 13.5 - Restart the Stratum Bridge

Enter the following command:

```powershell

python stratum_server.py pool.conf

```

Press Enter.

The Stratum bridge will load your existing configuration and reconnect to NitoCoin Core.

### 13.6 - Verify Operation

Look for:

```text

Initial job

Stratum listening

```

Your mining devices should reconnect automatically if they are powered on and configured correctly.

Verify that accepted shares begin appearing:

```text

share ok

```

If your miners cannot reconnect, verify that the mining computer's local IP address has not changed.

Leave NitoCoin Core and the Stratum PowerShell window running.

Your mining operation is now restored.

IMPORTANT:

Do not create a new pool.conf file every time you restart your computer. Doing so could overwrite your existing configuration.

---

## Step 14 - Safely Shut Down the Stratum Bridge

Before shutting down your mining computer:

1\. Open the PowerShell window running the Stratum bridge.

2\. Press Ctrl+C.

3\. Wait for the bridge to stop.

4\. Close the PowerShell window.

5\. Close NitoCoin Core normally.

6\. Allow NitoCoin Core to complete its shutdown process.

7\. Shut down Windows.

Never disconnect an external blockchain storage drive while NitoCoin Core is running.

Avoid forcing the computer to shut down while NitoCoin Core is writing blockchain or wallet data.

---

## Security Recommendations

- Keep your wallet backed up.

- Use strong RPC credentials.

- Never share wallet private keys.

- Never publish pool.conf.

- Restrict Stratum connections to authorized mining devices.

- Keep Windows Firewall enabled.

- Never expose RPC or Stratum ports directly to the internet.

- Prevent the mining computer from entering sleep mode while mining.

- Verify that the blockchain storage drive remains connected.

---

## Troubleshooting

For additional assistance, see:

[Troubleshooting Guide](TROUBLESHOOTING.md)

---

## Disclaimer

This software is provided as-is and is currently in beta development.

Mining rewards are not guaranteed.

Users are responsible for securing their computers, wallets, networks, and mining equipment.

---

## DIY EleKtronics

YouTube:

https://www.youtube.com/@DIYELEKTRONICKITS

GitHub:

https://github.com/Diyelektronics

Support the project:

https://ko-fi.com/diyelektronics

Consultation and installation assistance may be available through DIY EleKtronics.

Thank you for supporting the project.

Happy Mining!
