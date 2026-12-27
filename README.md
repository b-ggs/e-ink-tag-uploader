# e-ink-tag-uploader

A single-page web app for framing an image and sending it to a 4-color e-ink tag over Web Bluetooth.

| Tag | Bluetooth name | Screen | Official app |
| --- | --- | --- | --- |
| Peibanxing 1.54" 4-Color Anti-Lost Tracker (also sold as "ZHIMI \| Color E-ink Card Smart Tracker Find My Compatible Keychain") | `MS01` | 200×200 | InkCute |
| World Tag 4-Color E-Ink Tracker (also sold as "Smart Tracker Tag Eikon E Ink Screen for IOS Device Find My Tag Key Finder Wallet/Bag Tracker Bluetooth Finder") | `WORLD TAG` | 88×184 | Eikon |

## Use

Open the page in Chrome or Edge on macOS, Windows, Linux or Android. iOS browsers don't support Web Bluetooth.

1. Choose your tag. Each one has its own link (`#ms01`, `#world-tag`) that you can bookmark.
2. Close the tag's official app so it isn't holding the connection, and wake the tag.
3. Choose, drop or paste an image, then frame it: drag to move, scroll or pinch to zoom, and Shift+scroll or a two-finger twist to rotate.
4. Click **Connect**, pick your tag, then **Send to tag**. The screen redraws a few seconds later.

Locally, open `index.html` directly (`file://` counts as a secure context), or serve it from `localhost`.

## MS01 protocol

The tag runs on a Nordic chip. Images go over GATT service `00002760-08c2-11e1-9073-0e8ac72e1001`: you write to characteristic `…0001` (write without response) and the tag replies on `…0002` (notify). There is no pairing or encryption.

- **Command:** `58 54 45 01 <len> <sum(cmd+params) & 0xff> <cmd> <params…>`
- **Reply:** `58 54 45 04 <len> <ck> <cmd> <status>`, where status `0xff` means OK.
- **Image:** 200×200 pixels at 2 bits each, row-major and MSB first. Black is 0, white 1, yellow 2, red 3. The pixels are wrapped in an `XTEK` container:
  - Bytes 0–11: `"XTEK"`, a u32 checksum (sum of bytes 12 onward), and a u32 total length.
  - Then `0x01` and a u32 offset to the image header, which is 17.
  - The image header: 8 zero bytes, u32 width, u32 height, a compress flag, and a u32 data length.
  - Then the data. When it's smaller, the data is RLE-compressed in two halves as `(count, byte)` pairs.
- **Pages:** the container is split into pages of up to 1211 bytes. Each page has a 9-byte header: `58 54 45 02 <u16 len> <sum(bytes[7:]) & 0xff> <total> <index>`. Each page is written in packets of about 115 bytes.
- **Sequence:**
  1. `cmd 0x01 <u32 container length>` clears the tag's buffer.
  2. Send the pages.
  3. `cmd 0x04 00` commits the image. The tag replies `ff`, or `0x68` followed by a bitmap of the pages it received, so you can resend the missing ones.
  4. Disconnect. The tag only redraws after the connection drops.

## World Tag protocol

Images go over GATT service `FFF0`: you write to characteristic `FFF3` (write without response) and the tag replies on `FFF4` (notify). There is no pairing. Multi-byte values are big-endian.

- **Packet:** `BC <cmd> <u16 index> <r0> <r1> <len> <payload…> <u16 crc> AA`. Replies start with `CC` instead.
  - `r0` and `r1` are random. If `r0` is even, the payload is XORed with `r1`; if it's odd, the payload is plain.
  - The checksum is CRC-16/CCITT-FALSE over everything before it, after any XOR.
- **Image:** 88×184 pixels at 2 bits each, row-major and MSB first, uncompressed and rotated 180°. Red is 0, yellow 1, white 2, black 3.
- **Sequence:**
  1. `cmd 0xA1`, index `FFFF`, payload `<u8 chunk size> <u32 image length>`. The tag echoes it back.
  2. `cmd 0xA2` for each chunk of up to 200 bytes, about 300 ms apart. Indexes count from 1, and the last chunk uses `FFFF`.
  3. The tag replies with `cmd 0xF1` and a status: 0 is success, 5 low battery, 6 busy. It redraws without needing a disconnect.
- **Advertisement:** the manufacturer data (company ID `0x1A46`) ends with the screen's u16 width and height.
