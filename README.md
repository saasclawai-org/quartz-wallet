# Quartz Wallet

Android wallet app for the Quartz cryptocurrency network.

## Overview

Quartz Wallet is an Android app that connects to Quartz ESP32 miner devices over Bluetooth Low Energy (BLE). The ESP32 holds the private keys and signs all transactions — keys never touch the phone.

## Key Features

- 🔑 **Key management** — Setup new wallet or restore from BIP39 mnemonic. Keys live on ESP32 flash.
- 📡 **BLE connectivity** — Scan for nearby Quartz miners, pair, and connect. Auto-reconnect to last device.
- 💸 **Send/Receive** — Generate QR codes for receiving, scan QR to send. On-chain messages attached to transactions.
- 📊 **Mining monitor** — Real-time hashrate, blocks found, temperature, uptime.| Balance from node or LoRa mesh.
- 🔗 **Offline capable** —| Balance checks and payments work without internet. ESP32 relays via WiFi or LoRa mesh.
- 🛡️ **Secure wipe** — Factory reset ESP32 keys (irreversible). Mnemonic backup prompt before wipe.

## Architecture

```
┌─────────────┐    BLE    ┌──────────────┐   WiFi/LoRa   ┌──────────┐
│  Phone App  │◄─────────►│  ESP32 Miner │◄────────────►│  Gateway  │
│  (this)     │           │  (key holder)│               │  (VPS)    │
└─────────────┘           └──────────────┘               └──────────┘
```

### BLE GATT Service

| Characteristic | UUID (short) | Direction | Purpose |
|---|---|---|---|
| Wallet Setup | `qz01` | Phone→ESP32 | Init wallet, restore from mnemonic |
| Public Key | `qz02` | ESP32→Phone | Read-only wallet address |
| Sign Tx | `qz03` | Phone→ESP32 | Send unsigned tx, receive signature |
| Balance | `qz04` | Phone→ESP32 | Request balance (ESP32 queries node) |
| Mining Stats | `qz05` | ESP32→Phone | Notify hashrate, blocks, temp |
| Messages | `qz06` | ESP32→Phone | Notify on-chain messages received |
| Wipe | `qz07` | Phone→ESP32 | Factory reset (requires confirmation) |

### Security Model

- **Keys never leave ESP32** — All signing happens on-device
- **Phone is untrusted** — Compromised phone can't extract private keys
- **BLE pairing required** — Encrypted channel, bonded devices only
- **Transaction confirmation** — ESP32 beeps/blinks before signing (user must press button)
- **Mnemonic backup** — Shown once during setup, never stored on phone

## Screens

1. **Welcome** — Scan for devices, connect
2. **Setup** — New wallet or restore from seed
3. **Dashboard** —| Balance, hashrate, recent transactions
4. **Send** — Amount, recipient (QR scan or paste), optional message
5. **Receive** — QR code with wallet address
6. **Mining** — Detailed stats (blocks found, uptime, temperature, power)
7. **Messages** — On-chain message history
8. **Settings** — Node URL, currency display, wipe device

## Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose + Material 3
- **BLE:** Nordic Android-BLE-Library
- **QR:** ZXing (scanning) + custom encoder (generation)
- **Architecture:** MVVM + Repository pattern
- **Min SDK:** 26 (Android 8.0)
- **Target SDK:** 35

## Building

```bash
git clone https://github.com/saasclawai-org/quartz-wallet.git
cd quartz-wallet
./gradlew assembleDebug
```

## Related Repositories

- [`saasclawai-org/quartz`](https://github.com/saasclawai-org/quartz) — Core: reference node, whitepaper, website, roadmap
- [`saasclawai-org/quartz-miner`](https://github.com/saasclawai-org/quartz-miner) — ESP32 firmware (PUF mining, Ed25519, WOTS+)

## License

AGPL-3.0

## Status

> **✅ Active — code lives in the monorepo.** The wallet app is developed in [`saasclawai-org/quartz`](https://github.com/saasclawai-org/quartz) under `android/` (BLE + BIP-39 software wallet, current release v0.2.5). This repo holds the architecture notes only.
