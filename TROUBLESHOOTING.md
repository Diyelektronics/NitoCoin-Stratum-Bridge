# DIY EleKtronics NitoCoin Stratum Bridge

## Troubleshooting Guide

Version: v1.0.0-beta

This guide covers common problems encountered when installing and operating the DIY EleKtronics NitoCoin Stratum Bridge on Windows.

---

## 1. Python Is Not Recognized

Possible error:

&#x20;   python is not recognized as an internal or external command

Verify your Python installation:

&#x20;   python --version

Locate Python:

&#x20;   where.exe python

If Python is not installed, download it from:

https://www.python.org/downloads/

Make sure Add Python to PATH is selected during installation.

Close and reopen PowerShell after installation.

---

## 2. Python Dependencies or Syntax Errors

Open PowerShell inside the Stratum Bridge installation folder.

Install the listed requirements:

&#x20;   python -m pip install -r requirements.txt

Verify the source files:

&#x20;   python -m py_compile bitcoin_utils.py job_manager.py stratum_server.py

If no errors appear, the Python syntax check passed.

---

## 3. RPC Connection Refused

Possible causes:

- NitoCoin Core is not running.

- RPC is not enabled.

- Incorrect RPC port.

- Incorrect configuration file location.

- NitoCoin Core has not finished loading.

Test the RPC connection:

&#x20;   Test-NetConnection 127.0.0.1 -Port 8336

The expected result is:

&#x20;   TcpTestSucceeded : True

Verify that nito.conf contains:

&#x20;   server=1

&#x20;   rpcport=8336

&#x20;   rpcbind=127.0.0.1

&#x20;   rpcallowip=127.0.0.1

Restart NitoCoin Core after changing its configuration.

Never expose the RPC port to the internet.

---

## 4. RPC Authentication Failed

Possible errors:

&#x20;   HTTP 401 Unauthorized

&#x20;   RPC authentication failed

Verify that the RPC username and password in pool.conf match the credentials in nito.conf.

Check for spelling errors, extra spaces, and incorrect capitalization.

Never share your RPC credentials when requesting assistance.

---

## 5. Incorrect Blockchain Data Directory

If NitoCoin Core starts downloading the blockchain again or your expected wallet is missing, it may be using the wrong data directory.

Open PowerShell and enter:

&#x20;   Get-CimInstance Win32_Process -Filter "Name='nito-qt.exe'" | Format-List ProcessId,ExecutablePath,CommandLine

Check whether the executable is using a custom datadir argument.

You can also inspect debug.log in your expected data directory for the following message:

&#x20;   Using data directory

If using a custom blockchain storage location, ensure your desktop shortcut starts NitoCoin Core with the correct data directory.

Never delete blockchain or wallet files until you have verified their contents and created a wallet backup.

---

## 6. NitoCoin Core Is Not Synchronized

Open the NitoCoin Core RPC console.

Enter:

&#x20;   getblockchaininfo

Verify:

- The chain is main.

- Blocks and headers are equal or nearly equal.

- initialblockdownload is false.

- Verification progress is close to 1.

Check network connections using:

&#x20;   getconnectioncount

Allow NitoCoin Core to synchronize before starting the bridge.

---

## 7. Invalid NitoCoin Receiving Address

Verify your receiving address in the NitoCoin Core RPC console:

&#x20;   validateaddress YOUR_NITOCOIN_ADDRESS

The expected result includes:

&#x20;   "isvalid": true

Legacy P2PKH receiving addresses are recommended for this beta release.

Make sure the btcaddress field in pool.conf contains your actual NitoCoin receiving address.

Do not enter a Bitcoin address, private key, or wallet recovery phrase.

---

## 8. Invalid JSON Configuration

Possible errors:

&#x20;   JSONDecodeError

&#x20;   Expecting value

&#x20;   Expecting property name

Validate your configuration without displaying your credentials:

&#x20;   python -m json.tool pool.conf > $null

Check for:

- Missing quotation marks.

- Missing commas.

- Extra commas.

- Missing brackets.

- Incorrectly formatted settings.

If necessary, compare your configuration with pool.conf.example.

Back up your existing pool.conf before replacing it.

---

## 9. Stratum Bridge Will Not Start

Make sure NitoCoin Core is running and synchronized.

Open PowerShell inside the Stratum Bridge installation folder.

Verify that pool.conf exists:

&#x20;   Test-Path .\pool.conf

The expected result is:

&#x20;   True

Start the bridge:

&#x20;   python stratum_server.py pool.conf

Read any error messages displayed in PowerShell.

Do not repeatedly restart the bridge without investigating the error.

---

## 10. Stratum Port Already in Use

Possible error:

&#x20;   WinError 10048

Check whether port 3336 is already in use:

&#x20;   Get-NetTCPConnection -LocalPort 3336 -State Listen -ErrorAction SilentlyContinue

Another instance of the bridge or another application may already be using the port.

Identify the process before stopping it.

Do not terminate an unfamiliar process without verifying what it does.

---

## 11. Stratum Cannot Bind to the IP Address

Possible error:

&#x20;   WinError 10049

The IP address configured in pool.conf may no longer belong to your computer.

Check your current local IP address:

&#x20;   ipconfig

Update the serverurl setting in pool.conf if necessary.

The default Stratum port is 3336.

A DHCP reservation is recommended to prevent the mining computer's IP address from changing.

---

## 12. Mining Hardware Cannot Connect

Verify the following:

- The Stratum bridge is running.

- The miner is powered on.

- The miner is connected to your local network.

- The miner has the correct Stratum server IP address.

- The miner is using port 3336.

- Windows Firewall permits the connection.

- Guest network isolation is not blocking communication.

Example Stratum URL:

&#x20;   stratum+tcp://192.168.1.100:3336

Replace the example IP address with the actual IP address of your mining computer.

Check the listening port:

&#x20;   Get-NetTCPConnection -LocalPort 3336 -State Listen

If the bridge is listening only on 127.0.0.1, external mining hardware cannot connect.

Configure the bridge to listen on the mining computer's local network IP address.

---

## 13. Windows Firewall Issues

Check the firewall rules:

&#x20;   Get-NetFirewallRule -DisplayName "*NitoCoin Stratum*"

Verify that the authorized mining device's IP address is permitted.

Check that the trusted local network uses the Private network profile.

Do not disable Windows Firewall.

Do not forward Stratum or RPC ports through your internet router.

---

## 14. Miner Connects but Does Not Submit Shares

Possible causes:

- Share difficulty is too high for the mining hardware.

- Incorrect mining algorithm.

- Unsupported Stratum protocol features.

- Mining hardware configuration problems.

- Unstable network connection.

The default minimum and starting share difficulties are both 1000.

These settings are intended for ASIC mining hardware such as the Bitaxe.

Low-hashrate ESP32 mining hardware may require substantially lower difficulty settings.

ESP32 compatibility has not been verified for this beta release.

Changing share difficulty does not change the network block difficulty or increase the probability of finding a block at a fixed hashrate.

---

## 15. Understanding Accepted Shares

Example log entry:

&#x20;   share ok: job=0000000000000001, diff=2500.00/1000, worker=ADDRESS.Bitaxe01

Explanation:

- share ok: The submitted share was accepted.

- job: The assigned mining job identifier.

- 2500.00: The calculated difficulty of the submitted share.

- 1000: The assigned share difficulty.

- worker: The mining device identification.

An accepted share does not mean that a block has been solved.

A share must satisfy the network block target to qualify as a solved block.

---

## 16. Rejected or Stale Shares

Occasional rejected or stale shares can occur during normal mining.

Possible causes:

- A new network block was received.

- The miner submitted work from an expired job.

- Network latency.

- Duplicate submissions.

- Mining hardware errors.

- Incorrect miner configuration.

Frequent rejected shares should be investigated.

Check the Stratum logs and mining hardware statistics.

---

## 17. Accepted Shares but No Blocks Found

This is not necessarily a problem.

Solo mining is based on probability.

The time required to find a block depends on:

- Your mining hashrate.

- Network difficulty.

- Network conditions.

- Random chance.

A miner may find a block quickly or operate for an extended period without finding one.

Accepted shares confirm that the miner is submitting valid work, but do not guarantee that every part of block submission is functioning correctly.

Lowering share difficulty does not increase your mining hashrate or improve your chances of solving a block.

---

## 18. Block Solved but Not Accepted

Possible messages:

&#x20;   BLOCK SOLVED!

&#x20;   Block rejected

Possible causes:

- Another miner solved a competing block.

- The block template became stale.

- Network propagation delays.

- Block validation errors.

- Node synchronization problems.

Inspect the exact rejection reason in the Stratum logs.

Verify that NitoCoin Core is synchronized and has active network connections.

---

## 19. Orphaned Blocks

A block may initially appear in your wallet and later become orphaned if it is no longer part of the accepted blockchain.

Possible causes:

- Competing blocks.

- Blockchain reorganizations.

- Network propagation delays.

Orphaned block rewards are not spendable.

An orphaned block does not automatically indicate a problem with the Stratum bridge.

---

## 20. Mining Rewards Are Not Spendable

Newly generated mining rewards must satisfy the network's coinbase maturity requirements before they become spendable.

Check your NitoCoin Core wallet for immature mining rewards.

You can also inspect recent wallet transactions using the Core RPC console:

&#x20;   listtransactions "*" 20

A block reward may remain immature until the required number of confirmations has been reached.

Always verify mining rewards directly in NitoCoin Core.

---

## 21. Monitor the Stratum Log

The bridge maintains a log file:

&#x20;   logs\stratum.log

Open a separate PowerShell window inside the bridge installation folder.

Display the latest 30 lines:

&#x20;   Get-Content .\logs\stratum.log -Tail 30

Monitor the log continuously:

&#x20;   Get-Content .\logs\stratum.log -Tail 30 -Wait

Press Ctrl+C to stop monitoring.

Stopping this separate log-monitoring window does not stop the running Stratum bridge.

---

## 22. Restart After a Computer Shutdown or Power Outage

You do not need to reinstall the Stratum bridge after restarting your computer.

1\. Start NitoCoin Core.

2\. Allow the blockchain to synchronize.

3\. Open File Explorer.

4\. Navigate to your existing Stratum Bridge installation folder.

5\. Click the File Explorer address bar.

6\. Type powershell and press Enter.

7\. Enter the following command:

&#x20;   python stratum_server.py pool.conf

8\. Verify that the bridge obtains an initial mining job.

9\. Verify that the bridge is listening on port 3336.

10\. Confirm that your mining devices reconnect and submit accepted shares.

Do not recreate or overwrite your existing pool.conf file.

If the miners fail to reconnect, verify that the mining computer's IP address has not changed.

For detailed restart instructions, see Step 13 of INSTALL-WINDOWS.md.

---

## 23. Safely Stop the Stratum Bridge

Open the PowerShell window running the bridge.

Press Ctrl+C.

Wait for the bridge to stop.

Close NitoCoin Core normally before shutting down Windows.

Never disconnect an external blockchain storage drive while NitoCoin Core is running.

---

## 24. Requesting Technical Assistance

When requesting assistance, provide:

- Windows version.

- Python version.

- NitoCoin Core version.

- Stratum Bridge version.

- Mining hardware model.

- Relevant error messages.

- Relevant Stratum log entries.

- A description of the problem.

Remove all private information before sharing configuration files or logs.

Never share:

- RPC passwords.

- Wallet private keys.

- Wallet recovery phrases.

- Personal credentials.

---

## Disclaimer

This software is currently in beta development.

Mining rewards are not guaranteed.

The software is provided as-is, without warranty.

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
