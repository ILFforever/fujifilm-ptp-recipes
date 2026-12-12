# Bluetooth LE settings backup and restore

**TL;DR** — Fujifilm cameras have no Bluetooth command that writes a recipe on its own. Sending a
recipe over Bluetooth means asking the camera for a full settings backup, changing the custom-slot
bytes in that file, fixing the checksum, and restoring the whole file. The transport is the Bluetooth
LE file-transfer mechanism that Fujifilm's own XApp uses for its Backup / Restore feature. USB PTP
(`0xD18C` onwards, see [properties.md](../properties.md)) remains the only recipe-level write path.

**Status: static analysis only.** Nothing on this page has been captured from a camera or a
Bluetooth sniffer. Confidence labels follow [README.md](README.md): **CONFIRMED** = read directly in
code, **INFERRED** = strongly implied, **UNRESOLVED** = not determined.

## Sources

| Source | What it gave us |
|---|---|
| Fujifilm XApp 2.7.6 (Android) | Characteristic names and UUIDs, request and state values, restore chunk format and checksum. The authoritative reference. |
| Static analysis of the backup file | The file layout: header, compression, slot table, checksum, per-model sizes. Not checked against a real backup. |
| [libfuji](https://github.com/petabyt/libfuji) | Earlier public notes on the same UUIDs and a chunked file download, mostly unlabelled. |

No binaries, decompiled code or app assets are reproduced here, only protocol facts.

## What is and is not there

**CONFIRMED.** XApp 2.7.6 defines about 60 Fuji-specific GATT characteristics. The ones that touch
camera settings are backup request, backup state, restore request, restore state and the file
transfer set below. There is no characteristic for recipes, custom slots, film simulation or any
single setting. Other characteristics cover pairing, date and location sync, firmware update, log
transfer, image transfer settings, Wi-Fi launch, power and shooting.

**UNRESOLVED.** Only one XApp version was inspected. A body-specific characteristic added in a newer
camera or app release would not show up here.

## Characteristics

Names are XApp's own identifiers. UUIDs are shown lower-case.

### Requests and state

| Name | UUID | Direction | Value |
|---|---|---|---|
| `BACKUP_REQUEST` | `f14e7a88-6f57-4872-a69b-b47ef3295c9b` | write | `u16`: `0` none, `1` backup, `2` IPTC |
| `BACKUP_STATE` | `11438c83-cfb0-4511-841b-759e0d2321c8` | notify | `u16`: `0` not transferable, `1` transferable |
| `RESTORE_REQUEST` | `f1897eb9-a9aa-40f0-8ce6-2fa7915bc459` | write | `u16`: `0` none, `1` restore, `2` IPTC |
| `RESTORE_STATE` | `4b3a413c-230f-42bc-b3ed-b1db2eadee82` | notify | `u16`: `0` not transferable, `1` transferable |

The IPTC request type shows that the same mechanism carries the camera's IPTC settings file.

### File transfer

| Name | UUID | Direction | Content |
|---|---|---|---|
| `FILE_INFORMATION` | `c922ac69-9480-4348-8f4b-9ee29bc30d1d` | read / write | 44 bytes: 40-byte name, then `u32` size at offset 40 |
| `FILE_PARTIAL_SIZE` | `7f3400fe-17e7-4b80-8a0e-81b0343c1b49` | write | `u32` chunk size. XApp always writes `120`. |
| `FILE_TRANSFER_INDEX` | `051dd980-df9d-4472-a2e1-35811dd24ee1` | write | `u32` file index. The backup is file `0`. |
| `FILE_PARTIAL_DATA` | `ac0c799a-fa6c-4df5-bbc5-bb95cce7e6ea` | read / write | One chunk, see below |
| `FILE_TRANSACTION_STATE` | `2e27ed9f-5506-41cd-ba48-dac06669ad95` | notify | `u16` state, then `u16` sequence number |
| `FILE_TRANSFER_RESULT` | `68052e8a-fb91-404f-8847-0eb4be24308c` | write | `u16`: `0` failure, `1` success, `2` cancel, `3` finish |
| `FILE_NUMBER` | `e3fbbfcf-f326-4b0f-82cf-b00ae1b107a2` | read | Number of files available |

Their service is `af854c2e-b214-458e-97e2-912c4ecf2cb8` (XApp: `FILE_TRANSFER`). libfuji places the
two request characteristics under the camera-control service `6514eb81-4e8f-458d-aa2a-e691336cdfac`.
Which service holds the two state characteristics is **UNRESOLVED**: XApp finds every characteristic
by UUID and never names the service for them.

Transaction states (`FILE_TRANSACTION_STATE`): `0` error, `1` start transfer, `2` file transferring,
`3` finish file transfer, `4` finish file transfer process, `5` finish transfer, `6` none.

Integers are little-endian. **CONFIRMED** for the chunk header fields by agreement with libfuji's
packed structures, **INFERRED** for the rest.

## Chunk format

```
u16  sequence number
u32  data length
...  data (up to 120 bytes)
u16  checksum
```

**CONFIRMED** for restore (phone to camera):

- The file is cut into 120-byte chunks. Sequence numbers count up from `0`.
- The final chunk uses sequence number `0xFFFF`.
- XApp keeps one running sum of every file byte, as an unsigned byte value, across all chunks. On
  the final chunk it appends the low 16 bits of that sum to the chunk data, and the declared length
  includes those 2 extra bytes.
- The 2-byte checksum field at the end of the chunk carries the running sum on the final chunk.
  Its value on earlier chunks is **UNRESOLVED**.

For backup (camera to phone) the same four fields appear in XApp's reader. libfuji's own reader
treats the chunk as `u16 counter, u32 size, data`.

## Sequences

### Backup (camera to phone)

**CONFIRMED** steps, **INFERRED** order:

1. Subscribe to `FILE_TRANSACTION_STATE` and `BACKUP_STATE`.
2. Write `1` to `BACKUP_REQUEST`.
3. The camera notifies `BACKUP_STATE`. Stop if it is not `1`. XApp reports "camera busy".
4. Write `120` to `FILE_PARTIAL_SIZE` and `0` to `FILE_TRANSFER_INDEX`.
5. Read `FILE_INFORMATION`, then read `FILE_PARTIAL_DATA` repeatedly until the camera reports
   finish.
6. Write the result to `FILE_TRANSFER_RESULT`.

### Restore (phone to camera)

**CONFIRMED** steps, **INFERRED** order:

1. Subscribe to `FILE_TRANSACTION_STATE` and `RESTORE_STATE`.
2. Write `1` to `RESTORE_REQUEST`.
3. Wait for `RESTORE_STATE` to read `1`.
4. Write `120` to `FILE_PARTIAL_SIZE`.
5. Wait for the transaction state to become `1` (start transfer), then write `FILE_INFORMATION`.
6. Write each chunk to `FILE_PARTIAL_DATA`, waiting on the transaction state between chunks.
7. On the camera's finish notification, write the result to `FILE_TRANSFER_RESULT`.

Exactly where `FILE_TRANSFER_INDEX` and the intermediate result writes fall in the restore order is
**UNRESOLVED**. XApp logs failures for each of those writes.

## Backup file layout

**INFERRED** from static analysis, not checked against a real backup.

| Item | Detail |
|---|---|
| Wire form | zlib-compressed. The inflated length is checked against a per-model expected size before the file is accepted. |
| Header | Bytes `0`–`15` are the ASCII text `FUJIFILMX-BACKUP`. |
| Model name | Bytes `20`–`51`, NUL-padded. Must equal the expected model name. A file from another body is rejected. |
| Slot table | C1–C7 are the **last** `7 × slot size` bytes of the file. Slot *n* starts at `file size − 7 × slot size + (n − 1) × slot size`. |
| Slot contents | A name string and one byte (or two) per setting at fixed offsets, translated through a per-field value table. |
| Checksum | 4 bytes, little-endian. The sum of every file byte outside those 4 bytes. After an edit, the change in that sum is added to the stored value. |

Layouts seen:

| Body | Inflated size | Slots | Slot size | Checksum offset |
|---|---|---|---|---|
| X-T30 II | 38,780 | 7 | 1,024 | 184 |
| X100V | 38,780 | 7 | 1,024 | 184 |
| X-T3, X-T30 | per model | 7 | 256 | 176 |

Backup bytes map to the property codes `0xD190`–`0xD1A2`, so the slot block is built from
the same settings that USB PTP exposes. The full per-model offset tables are **UNRESOLVED** and not
extracted yet.

## What this means for implementers

- **A restore replaces everything**, not only the slots. To leave other settings untouched, write
  back the original bytes outside the slot table. Anything that edits the file has to do the same.
- **The file must match the body.** Check the model name and inflated size before any
  write. Whether the camera itself rejects a mismatched or newer-firmware file is **UNRESOLVED**.
- **Support is per body.** Bluetooth backup needs a Bluetooth-capable camera and a matching
  per-model layout. USB PTP does not depend on either.
- **Pairing** uses the same `pairing key` and `device name` characteristics libfuji documents. A client
  that reuses an existing paired connection skips it.

## Open questions

1. Real backup captured from a camera: confirm the header, compression and slot offsets above.
2. Value of the per-chunk checksum field before the final chunk.
3. Service that owns `BACKUP_STATE` and `RESTORE_STATE`.
4. Order of `FILE_TRANSFER_INDEX` and result writes during restore.
5. Whether a camera refuses a restore from a different firmware version.
6. Per-model slot offset tables for every Bluetooth body.

## Reproducing this

Needs the XApp APK pulled from a phone with `adb pull`, and a Java decompiler such as jadx.
Decompiled output is not checked in. XApp keeps readable package names, so start from
`BTCameraModel` and `BTConstans`. The backup header text `FUJIFILMX-BACKUP` is a useful search string
for the file layout.
