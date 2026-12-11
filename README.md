# MusicBee

MusicBee turns NFC cards into playback controls for a Google Cast speaker. The ESP32 sends the scanned card UID to the Node.js backend at `POST /api/v1/cards/{uid}/play`. The backend looks up the card and starts playback.

## Backend

Run from the root of this repository with Node.js 18 or later and npm installed.

```sh
cd backend
cp .env.example .env
npm ci
npm start
```

Open [the card dashboard](http://localhost:8080/upload-test.html) or [the health endpoint](http://localhost:8080/api/v1/healthz). Card assignments are stored locally in `backend/data/config.json`. To play media, the reader and speaker must be able to reach the backend on the local network.

## ESP32 firmware

Install PlatformIO Core. From the repository root, copy the example and edit `include/secrets.h` inside the firmware directory to set your Wi-Fi credentials, backend host and port.

```sh
cd esp32
cp include/secrets.example.h include/secrets.h
```

Build the environment for your reader:

```sh
pio run -e esp32-s3-devkitc-1-pn532
# or
pio run -e esp32-s3-devkitc-1-rc522
```

See the [firmware guide](esp32/README.md) for wiring and flashing. For OTA updates, configure `backend/data/firmware-manifest.json` with your own firmware version and binary URL.

## Source and license

The backend was imported from [ale-fra/musicbee-backend at df447c7](https://github.com/ale-fra/musicbee-backend/tree/df447c7953145f3196aeccb6db0c6389f6893afa) and the firmware from [ale-fra/musicbee-hardware at 7890015](https://github.com/ale-fra/musicbee-hardware/tree/7890015a6fea5243ab986ed47204e0188597f570).

MusicBee is distributed under the [Apache License 2.0](LICENSE).
