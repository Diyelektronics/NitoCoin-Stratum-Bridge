# DIY EleKtronics NitoCoin Stratum Bridge

**Version: v1.0.0-beta**

A Python-based Stratum v1 bridge designed for solo mining NitoCoin (NITO) using your own local NitoCoin Core node.

Developed and adapted by DIY EleKtronics.

## Overview

This bridge allows compatible SHA-256 mining hardware to communicate with NitoCoin Core without relying on an external mining pool.

Mining hardware connects to the Stratum bridge, which obtains block templates from NitoCoin Core, validates submitted shares, and submits solved blocks directly to the node.

## Features

- Local NitoCoin solo mining
- Stratum v1 protocol
- SHA-256d mining
- Automatic block template updates
- Server-side share validation
- Automatic submission of solved blocks
- Variable difficulty management
- Version rolling support
- Configurable coinbase signature
- Console and file logging
- No external mining pool fees

## Testing Status

The operational bridge has successfully mined NitoCoin mainnet blocks using Bitaxe mining hardware.

Legacy P2PKH wallet address conversion has been verified against NitoCoin Core.

Other wallet address types and mining hardware may require additional testing.

## Requirements

- Windows 10 or Windows 11
- Python 3.10 or newer
- Git
- Fully synchronized NitoCoin Core node
- Compatible SHA-256 mining hardware
- Valid NitoCoin legacy receiving address

## Default Configuration

| Setting | Default |
| --- | --- |
| RPC address | 127.0.0.1 |
| RPC port | 8336 |
| Stratum port | 3336 |
| Minimum share difficulty | 1000 |
| Starting share difficulty | 1000 |
| Pool tag | DIY-EleKtronics |
| Donation | 0% |
| ZMQ | Disabled |

The default Stratum listening address is localhost. LAN miners require additional network configuration.

## Installation

Follow the complete step-by-step instructions:

- [Windows Installation Guide](INSTALL-WINDOWS.md)
- [Troubleshooting Guide](TROUBLESHOOTING.md)

The Windows installation guide also includes instructions for restarting the Stratum bridge after a complete computer shutdown.

## Quick Start

Copy the example configuration:

```powershell
Copy-Item pool.conf.example pool.conf
```

Edit pool.conf with your RPC credentials, NitoCoin receiving address, and Stratum listening address.

Start NitoCoin Core and allow it to synchronize.

Start the bridge:

```powershell
python stratum_server.py pool.conf
```

## Security

- Never publish your personal pool.conf file.
- Never share RPC passwords or wallet private keys.
- Keep the Core RPC interface restricted to localhost.
- Restrict Stratum access to authorized mining devices.
- Do not expose the bridge directly to the public internet.
- Back up your NitoCoin wallet regularly.

## Current Limitations

This is beta software intended for personal solo mining.

- No multi-user payout accounting.
- No guaranteed mining rewards.
- Not hardened for public mining pool operation.
- Legacy P2PKH receiving addresses are recommended.
- Low-hashrate ESP32 mining hardware has not been verified for this release.

## Disclaimer

This software is provided as-is, without warranty. Users are responsible for securing their computers, wallets, network connections, and mining equipment.

## License

MIT License. See LICENSE for details.

## DIY EleKtronics

YouTube: https://www.youtube.com/@DIYELEKTRONICKITS

GitHub: https://github.com/Diyelektronics

Support the project: https://ko-fi.com/diyelektronics

Consultation and installation assistance may be available through DIY EleKtronics.
