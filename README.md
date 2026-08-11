# Quartz Wallet

Android wallet app for the Quartz network.

## Planned Features

- 🔑 **Key management** — BIP39 mnemonic, Ed25519 keys stored on ESP32
- 📡 **BLE connectivity** — Connect to Quartz miner devices over Bluetooth
- 💸 **Send/Receive** — QR code payments, on-chain messaging
- ⛏️ **Mining monitor** — View hashrate, blocks found, balance
- 🔗 **Offline capable** — Wallet works without internet (via BLE → ESP32 → LoRa mesh)

## Architecture

The wallet app communicates exclusively over BLE with an ESP32 miner device. The ESP32 holds the private keys and signs transactions. This means:

- **No keys on the phone** — Keys never leave the ESP32's flash
- **Works offline** — No internet needed for balance checks or payments
- **Secure by design** — Even a compromised phone can't extract private keys

## Status

🚧 **Not started** — Architecture planning phase.

See `saasclawai-org/quartz` for the core project and `saasclawai-org/quartz-miner` for ESP32 firmware.
