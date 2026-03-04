<h1 align="center">Bot Telegram PPOB 🤖</h1>
<p>
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.0-blue.svg?cacheSeconds=2592000" />
  <a href="#" target="_blank">
    <img alt="License: ISC" src="https://img.shields.io/badge/License-ISC-yellow.svg" />
  </a>
</p>

> Bot Telegram PPOB berbasis Node.js dengan integrasi Digiflazz dan Midtrans. Bot ini memungkinkan pengguna melakukan pembelian produk digital seperti pulsa, paket data, token PLN, dan voucher game secara otomatis melalui API Digiflazz. Sistem pembayaran deposit menggunakan Midtrans (QRIS) dengan callback otomatis yang menambah saldo pengguna. Menyediakan fitur manajemen user, transaksi real-time, notifikasi status, dan mode admin/owner untuk memantau aktivitas bot.

## ⚙️ Konfigurasi `.env`

Edit file `.env` pada root project Anda dan isi dengan konfigurasi berikut:

```env

# Digifalz Configuration
- DIGIFALZ_API_KEY=your_digifalz_production_key
- usernameDigi=your_username_digiflaz

- Add whitelist IP Digiflaz Di: https://member.digiflazz.com/buyer-area/connection/api

# Midtrans Configuration
server_key_midrans=your_midtrans_server_key
client_key_midrans=your_midtrans_client_key
# Bot Configuration
api_bot_tele=your_bot_token
```
* [Get username digiflaz](https://member.digiflazz.com/buyer-area/connection/api)
* [Get API KEY digiflaz](https://member.digiflazz.com/buyer-area/connection/api)
* [Get server key midrans](https://dashboard.midtrans.com/settings/access-keys)
* [Get client key midrans](https://dashboard.midtrans.com/settings/access-keys)
* [Get bot token telegram](https://t.me/BotFather)
* [Get user id telegram](https://t.me/cekTeleID_bot)


## Install

1. **Clone the repository:**

    ```bash
    git clone https://github.com/Agussxzy/bot_telegram_ppob.git
    cd bot_telegram_ppob
    ```

2. **Install the dependencies:**

    ```bash
    npm install
    ```

3. **Run the bot:**

    ```bash
    npm start
    ```

## Author

👤 **Muhammad Agus**

* Github: [@Agussxzy](https://github.com/Agussxzy)

## Show your support

Give a ⭐️ if this project helped you!

