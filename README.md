# latch

Flutter uploader for NFC-powered e-paper tags.

## What This App Does

- Uploads an image from gallery.
- Resizes/crops to the panel resolution: `240x416`.
- Converts to monochrome `1-bit` (with optional dithering/invert).
- Packs pixels into a raw frame buffer (`12480` bytes).
- Writes to tag with either:
	- `IsoDep Raw` command mode (recommended for e-paper transfer)
	- `NDEF` mode (only for very small payloads)

## Why IsoDep Raw Mode

Your NFC scan shows low NDEF capacity (around 498 bytes), which is too small for
a full 1-bit image frame. Full-frame transfer typically needs command/chunk
upload over ISO-DEP APDUs.

## Setup

1. Install Flutter dependencies:

```bash
flutter pub get
```

2. Run on Android phone with NFC:

```bash
flutter run
```

## Protocol Configuration

In `IsoDep Raw` mode, fill these fields from your tag vendor protocol docs:

- `Chunk APDU Prefix (hex)`
- `Chunk size bytes`
- `Init APDUs` (optional, one command per line)
- `Finalize APDUs` (optional, one command per line)

Default chunk prefix is `90D60000` as a placeholder pattern only.
Replace it with your panel/tag specific APDU format.
