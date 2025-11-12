# NEXRAD Level II Binary File Format Specification

## Version and Scope

**Document Version:** 1.0
**Date:** 2025-11-12
**Scope:** Complete specification of NEXRAD (WSR-88D) Level II Archive binary file format, including all message types supported by Py-ART and historical formats from the past 30 years.

This specification is based on:
- NOAA Interface Control Document 2620010E: "Interface Control Document for the Archive II/User" RPG Build 12.0
- NOAA Interface Control Document 2620002M: "Interface Control Document for the RDA/RPG" Open Build 13.0
- Py-ART implementation and 30+ years of operational NEXRAD data

---

## Table of Contents

1. [Overview](#overview)
2. [File Structure](#file-structure)
3. [Binary Encoding Conventions](#binary-encoding-conventions)
4. [Volume Header](#volume-header)
5. [Compression](#compression)
6. [Message Structure](#message-structure)
7. [Message Type 31: Digital Radar Generic Format](#message-type-31-digital-radar-generic-format)
8. [Message Type 1: Legacy Digital Radar Data](#message-type-1-legacy-digital-radar-data)
9. [Message Type 5: Volume Coverage Pattern](#message-type-5-volume-coverage-pattern)
10. [Message Type 29: Data Moment Messages](#message-type-29-data-moment-messages)
11. [Data Blocks](#data-blocks)
12. [Radar Moments](#radar-moments)
13. [Data Encoding and Scaling](#data-encoding-and-scaling)
14. [Historical Format Variations](#historical-format-variations)
15. [Complete Structure Reference](#complete-structure-reference)

---

## 1. Overview

NEXRAD Level II files contain the base (unprocessed) data from WSR-88D weather surveillance radars. These files are also known as:
- NEXRAD Archive Level II
- WSR-88D Archive Level 2
- Archive II format
- .ar2v files

### Key Characteristics

- **Binary Format:** Big-endian byte order throughout
- **Record-Based:** Fixed-size records of 2432 bytes (except for Message 29)
- **Compression:** Supports BZ2 compression at the record level
- **Message Types:** Multiple message types for different data purposes
- **Dual Format Support:** Modern Message Type 31 and legacy Message Type 1

### Data Availability

- **NOAA National Climate Data Center (NCDC):** Historical and recent archive data
- **UCAR THREDDS Data Server:** Real-time and recent data
- **AWS S3 NOAA NEXRAD Archive:** Cloud-based access to historical data

---

## 2. File Structure

A NEXRAD Level II file consists of:

```
┌─────────────────────────────────────┐
│ VOLUME HEADER (24 bytes)            │
├─────────────────────────────────────┤
│ COMPRESSION RECORD (12 bytes)       │  ← Indicates compression method
├─────────────────────────────────────┤
│ RECORD 1 (2432 bytes)               │  ← Message Type 31, 5, 1, etc.
├─────────────────────────────────────┤
│ RECORD 2 (2432 bytes)               │
├─────────────────────────────────────┤
│ ...                                 │
├─────────────────────────────────────┤
│ RECORD N (2432 bytes)               │
└─────────────────────────────────────┘
```

### File Processing Workflow

1. Read 24-byte volume header
2. Read 12-byte compression record to determine compression
3. If compressed (BZ2), decompress all subsequent data
4. Parse individual 2432-byte records
5. Extract messages based on message type field in each record header

---

## 3. Binary Encoding Conventions

All NEXRAD Level II data uses **big-endian** byte order.

### Data Type Codes

The following codes are used throughout this specification to describe binary structure fields:

| Code   | Description                      | Python struct | Size (bytes) |
|--------|----------------------------------|---------------|--------------|
| CODE1  | 1-byte code                      | `B`           | 1            |
| CODE2  | 2-byte code                      | `H`           | 2            |
| INT1   | 1-byte unsigned integer          | `B`           | 1            |
| INT2   | 2-byte unsigned integer (short)  | `H`           | 2            |
| INT4   | 4-byte unsigned integer (long)   | `I`           | 4            |
| SINT1  | 1-byte signed integer            | `b`           | 1            |
| SINT2  | 2-byte signed integer (short)    | `h`           | 2            |
| SINT4  | 4-byte signed integer (long)     | `i`           | 4            |
| REAL4  | 4-byte IEEE 754 floating point   | `f`           | 4            |
| REAL8  | 8-byte IEEE 754 floating point   | `d`           | 8            |

### String Encoding

- Strings are ASCII encoded
- Fixed-length fields padded with spaces or nulls
- ICAO identifiers are 4-character ASCII strings

---

## 4. Volume Header

The volume header is the first 24 bytes of every NEXRAD Level II file.

**Reference:** Figure 1 in ICD 2620010E, page 7-2

### Structure

| Byte Offset | Field      | Type | Size | Description                                    |
|-------------|------------|------|------|------------------------------------------------|
| 0-8         | tape       | 9s   | 9    | Volume identifier (e.g., "AR2V0006.")          |
| 9-11        | extension  | 3s   | 3    | Extension number (e.g., "501")                 |
| 12-15       | date       | INT4 | 4    | Julian date (days since 1970-01-01)            |
| 16-19       | time       | INT4 | 4    | Milliseconds since midnight UTC                |
| 20-23       | icao       | 4s   | 4    | ICAO radar identifier (e.g., "KATX")           |

### Field Details

#### tape (Volume Identifier)
- Always begins with "AR2V" for Archive Level II
- Version number follows (e.g., "AR2V0006.")
- Versions: 0001 through 0006+ seen in operational data

#### extension
- Volume extension number as ASCII string
- Typically "001", "501", etc.
- Used when volumes span multiple files (rare in modern data)

#### date (Julian Date)
- Modified Julian date: days since January 1, 1970
- Formula: `datetime(1970, 1, 1) + timedelta(days=date)`
- Example: 15904 = July 17, 2013

#### time (Milliseconds)
- Milliseconds since midnight UTC
- Range: 0 to 86,399,999 (24 hours)
- Example: 71424000 = 19:50:24.000 UTC

#### icao (Station Identifier)
- Four-character ICAO identifier
- US radars begin with 'K' (e.g., KATX, KDIX, KFTG)
- Test radars may begin with 'T' (TJUA, TSJU)
- Used for station location lookup

### Example Parsing (Python)

```python
import struct

# Read volume header
with open('nexrad_file.ar2v', 'rb') as f:
    header_bytes = f.read(24)

header = struct.unpack('>9s3sII4s', header_bytes)
tape, extension, date, time_ms, icao = header

print(f"Volume: {tape.decode()}")
print(f"Extension: {extension.decode()}")
print(f"Date (Julian): {date}")
print(f"Time (ms): {time_ms}")
print(f"ICAO: {icao.decode()}")
```

---

## 5. Compression

NEXRAD Level II files support BZ2 (bzip2) compression applied to the data following the compression record.

### Compression Record

The compression record immediately follows the volume header (bytes 24-35).

| Byte Offset | Field         | Size | Description                              |
|-------------|---------------|------|------------------------------------------|
| 24-27       | control_word  | 4    | Control word (purpose undefined)         |
| 28-29       | compression   | 2    | Compression indicator                    |
| 30-35       | reserved      | 6    | Reserved/unused                          |

**Total Size:** 12 bytes

### Compression Indicator Values

The 2-byte field at bytes 28-29 indicates the compression method:

| Value    | Description                              | Action                        |
|----------|------------------------------------------|-------------------------------|
| `b"BZ"`  | BZ2 compressed                           | Decompress using bzip2        |
| `b"\x00\x00"` | Uncompressed (modern format)      | Read data as-is               |
| `b"\x09\x80"` | Uncompressed (legacy CTM format)  | Read data as-is               |
| Other    | Unknown                                  | Error - unsupported format    |

### Legacy CTM Information

In older files (pre-2000s), the compression record held Channel Terminal Manager (CTM) information:
- Bytes 28-29 contained the record size (2432) as big-endian unsigned short
- Encoded as `b"\x09\x80"` = `struct.pack('>H', 2432)`
- Modern files zero out this section

### Decompression Algorithm

BZ2 compression is applied in blocks. Multiple BZ2 streams may be concatenated in a single file.

#### Decompression Process

1. Skip volume header (24 bytes) and control word (4 bytes)
2. Initialize BZ2 decompressor
3. Decompress data starting at byte 28
4. If unused data remains, it's the start of the next BZ2 stream
5. Repeat decompression for each subsequent stream, skipping 4-byte control words
6. Skip the first 12 bytes of decompressed output (compression record duplicate)

#### Python Example

```python
import bz2

def decompress_nexrad(file_handle):
    file_handle.seek(0)
    cbuf = file_handle.read()  # Read entire file

    decompressor = bz2.BZ2Decompressor()
    skip = 24 + 4  # Volume header + control word
    buf = bytearray(decompressor.decompress(cbuf[skip:]))

    # Handle multiple BZ2 streams
    while len(decompressor.unused_data):
        cbuf = decompressor.unused_data
        decompressor = bz2.BZ2Decompressor()
        buf += decompressor.decompress(cbuf[4:])  # Skip control word

    # Skip compression record duplicate in decompressed data
    return buf[12:]
```

---

## 6. Message Structure

All messages in NEXRAD Level II files follow a common structure with a message header.

### Record Size

**Constant:** 2432 bytes per record (except Message Type 29)

### Message Header

Every record begins with a 12-byte message header.

**Reference:** Table II, ICD 2620002M, page 3-7

| Byte Offset | Field     | Type  | Description                                      |
|-------------|-----------|-------|--------------------------------------------------|
| 0-1         | size      | INT2  | Message size in halfwords (excluding header)     |
| 2           | channels  | INT1  | RDA channel identifier                           |
| 3           | type      | INT1  | Message type (1, 5, 29, 31, etc.)                |
| 4-5         | seq_id    | INT2  | Message sequence number                          |
| 6-7         | date      | INT2  | Julian date (days since 1970-01-01)              |
| 8-11        | ms        | INT4  | Milliseconds since midnight                      |
| 12-13       | segments  | INT2  | Number of segments (for segmented messages)      |
| 14-15       | seg_num   | INT2  | Segment number                                   |

### Message Types

| Type | Description                                      | Support           |
|------|--------------------------------------------------|-------------------|
| 1    | Digital Radar Data (Legacy)                      | Full              |
| 2    | RDA Status Data                                  | Not parsed        |
| 3    | Performance/Maintenance Data                     | Not parsed        |
| 4    | Console Message                                  | Not parsed        |
| 5    | Volume Coverage Pattern Data                     | Full              |
| 6    | RDA Control Commands                             | Not parsed        |
| 7    | Volume Coverage Pattern Data (alternative)       | Treated as Type 5 |
| 13   | Clutter Filter Bypass Map                        | Not parsed        |
| 15   | Clutter Filter Map                               | Not parsed        |
| 18   | RDA Adaptation Data                              | Not parsed        |
| 29   | Data Moment Messages (variable length)           | Recognized        |
| 31   | Digital Radar Generic Format (Modern)            | Full              |

### Message Size Calculation

For **Message Type 31** and **Type 1**:
```
actual_message_size = (size * 2) - 4
```

The size field contains the number of halfwords (2-byte units), and the -4 adjustment accounts for header bytes already read.

For **Message Type 29**:
```
If size == 65535:
    actual_message_size = (segments << 16) | seg_num
else:
    actual_message_size = size * 2
```

Message Type 29 uses an extended size encoding for large messages.

---

## 7. Message Type 31: Digital Radar Generic Format

Message Type 31 is the modern NEXRAD data format, introduced in the early 2000s. It provides enhanced dual-polarization capabilities and flexible data block structure.

**Reference:** Table XVII, ICD 2620002M, pages 3-87 to 3-89

### Message 31 Header

The Message 31 header follows the standard 12-byte message header.

| Byte Offset | Field                | Type  | Description                                    |
|-------------|----------------------|-------|------------------------------------------------|
| 0-3         | id                   | 4s    | Message identifier ("RAD0", "RAD1", etc.)      |
| 4-7         | collect_ms           | INT4  | Milliseconds of day for radial collection      |
| 8-9         | collect_date         | INT2  | Julian date of radial collection               |
| 10-11       | azimuth_number       | INT2  | Radial number within elevation scan            |
| 12-15       | azimuth_angle        | REAL4 | Azimuth angle in degrees (0.0 to 360.0)        |
| 16          | compress_flag        | CODE1 | Compression flag (0=uncompressed)              |
| 17          | spare_0              | INT1  | Spare byte                                     |
| 18-19       | radial_length        | INT2  | Radial length in bytes                         |
| 20          | azimuth_resolution   | CODE1 | Azimuth resolution spacing (1=0.5°, 2=1.0°)    |
| 21          | radial_spacing       | CODE1 | Radial spacing code                            |
| 22          | elevation_number     | INT1  | Elevation number within volume scan (1-based)  |
| 23          | cut_sector           | INT1  | Cut sector number                              |
| 24-27       | elevation_angle      | REAL4 | Elevation angle in degrees                     |
| 28          | radial_blanking      | CODE1 | Radial blanking status                         |
| 29          | azimuth_mode         | SINT1 | Azimuth indexing mode                          |
| 30-31       | block_count          | INT2  | Number of data blocks in this message          |
| 32-35       | block_pointer_1      | INT4  | Byte offset to Volume Data Block (VOL)         |
| 36-39       | block_pointer_2      | INT4  | Byte offset to Elevation Data Block (ELV)      |
| 40-43       | block_pointer_3      | INT4  | Byte offset to Radial Data Block (RAD)         |
| 44-47       | block_pointer_4      | INT4  | Byte offset to first moment data (often REF)   |
| 48-51       | block_pointer_5      | INT4  | Byte offset to second moment (often VEL)       |
| 52-55       | block_pointer_6      | INT4  | Byte offset to third moment (often SW)         |
| 56-59       | block_pointer_7      | INT4  | Byte offset to fourth moment (often ZDR)       |
| 60-63       | block_pointer_8      | INT4  | Byte offset to fifth moment (often PHI)        |
| 64-67       | block_pointer_9      | INT4  | Byte offset to sixth moment (often RHO)        |
| 68-71       | block_pointer_10     | INT4  | Byte offset to seventh moment (often CFP)      |

**Total Size:** 72 bytes (following the 12-byte message header)

### Field Details

#### id (Message Identifier)
- 4-character ASCII string
- Typically "RAD0" or "RAD1"
- Channel 0 or Channel 1 designation

#### collect_ms and collect_date
- Precise timestamp of radial data collection
- Combined to create full datetime
- May differ slightly from message header timestamp

#### azimuth_number
- Sequential radial number within the elevation scan
- 1-based indexing
- Typically 360-720 radials per elevation depending on azimuth resolution

#### azimuth_angle
- Antenna azimuth position in degrees
- Range: 0.0° to 360.0°
- 0° = North, 90° = East, 180° = South, 270° = West
- Stored as 4-byte IEEE 754 float

#### azimuth_resolution
- Indicates spacing between radials
- Values:
  - 1 = 0.5° spacing (high resolution, ~720 radials)
  - 2 = 1.0° spacing (standard resolution, ~360 radials)

#### elevation_number
- Elevation scan number within the volume
- 1-based indexing
- VCP determines number of elevation scans
- Typical range: 1 to 14 (varies by VCP)

#### elevation_angle
- Antenna elevation angle in degrees
- Range: -1.0° to 90.0°
- Stored as 4-byte IEEE 754 float
- Negative angles used for calibration scans

#### block_count
- Number of data blocks following this header
- Typical range: 3 to 10
- Includes metadata blocks (VOL, ELV, RAD) and moment blocks

#### block_pointer_X (10 pointers)
- Byte offsets from the start of the Message 31 header
- 0 indicates block not present
- Used to locate VOL, ELV, RAD, and moment data blocks
- Moment assignment varies by scan strategy

### Data Block Identification

Each block pointer points to a data block that begins with:
- 1 byte: Block type identifier ('R', 'D')
- 3 bytes: Block name (e.g., "VOL", "ELV", "RAD", "REF", "VEL")

Common block pointer mappings:
- `block_pointer_1` → VOL (Volume Data Constant)
- `block_pointer_2` → ELV (Elevation Data Constant)
- `block_pointer_3` → RAD (Radial Data Constant)
- `block_pointer_4` → REF (Reflectivity)
- `block_pointer_5` → VEL (Velocity)
- `block_pointer_6` → SW (Spectrum Width)
- `block_pointer_7` → ZDR (Differential Reflectivity)
- `block_pointer_8` → PHI (Differential Phase)
- `block_pointer_9` → RHO (Correlation Coefficient)
- `block_pointer_10` → CFP (Clutter Filter Power)

**Note:** The assignment of moments to specific pointers varies depending on VCP and scan strategy. Always check the 3-character block name to identify the data type.

---

## 8. Message Type 1: Legacy Digital Radar Data

Message Type 1 is the legacy NEXRAD data format used from the WSR-88D program inception (1990s) until the introduction of Message Type 31 in the early 2000s.

**Reference:** Table III, ICD 2620010E, pages 3-7 and following

### Limitations

- No dual-polarization support (REF, VEL, SW only)
- No location information (requires station lookup)
- Integer-encoded angles with lower precision
- Fixed data layout (less flexible than Type 31)

### Message 1 Header

The Message 1 header follows the standard 12-byte message header.

| Byte Offset | Field                | Type  | Description                                    |
|-------------|----------------------|-------|------------------------------------------------|
| 0-3         | collect_ms           | INT4  | Milliseconds of day                            |
| 4-5         | collect_date         | INT2  | Julian date                                    |
| 6-7         | unambig_range        | SINT2 | Unambiguous range (tenths of km)               |
| 8-9         | azimuth_angle        | CODE2 | Azimuth angle (scaled)                         |
| 10-11       | azimuth_number       | INT2  | Radial number                                  |
| 12-13       | radial_status        | CODE2 | Radial status flags                            |
| 14-15       | elevation_angle      | INT2  | Elevation angle (scaled)                       |
| 16-17       | elevation_number     | INT2  | Elevation scan number                          |
| 18-19       | sur_range_first      | CODE2 | First gate of surveillance data (meters)       |
| 20-21       | doppler_range_first  | CODE2 | First gate of Doppler data (meters)            |
| 22-23       | sur_range_step       | CODE2 | Surveillance gate spacing (meters)             |
| 24-25       | doppler_range_step   | CODE2 | Doppler gate spacing (meters)                  |
| 26-27       | sur_nbins            | INT2  | Number of surveillance bins                    |
| 28-29       | doppler_nbins        | INT2  | Number of Doppler bins                         |
| 30-31       | cut_sector_num       | INT2  | Cut sector number                              |
| 32-35       | calib_const          | REAL4 | Calibration constant                           |
| 36-37       | sur_pointer          | INT2  | Byte offset to surveillance (REF) data         |
| 38-39       | vel_pointer          | INT2  | Byte offset to velocity data                   |
| 40-41       | width_pointer        | INT2  | Byte offset to spectrum width data             |
| 42-43       | doppler_resolution   | CODE2 | Doppler velocity resolution (2=0.5m/s, 4=1m/s) |
| 44-45       | vcp                  | INT2  | Volume Coverage Pattern number                 |
| 46-53       | spare_1              | 8s    | Spare bytes                                    |
| 54-55       | spare_2              | 2s    | Spare bytes                                    |
| 56-57       | spare_3              | 2s    | Spare bytes                                    |
| 58-59       | spare_4              | 2s    | Spare bytes                                    |
| 60-61       | nyquist_vel          | SINT2 | Nyquist velocity (scaled)                      |
| 62-63       | atmos_attenuation    | SINT2 | Atmospheric attenuation                        |
| 64-65       | threshold            | SINT2 | Threshold parameter                            |
| 66-67       | spot_blank_status    | INT2  | Spot blanking status                           |
| 68-99       | spare_5              | 32s   | Spare bytes                                    |

**Total Size:** 100 bytes (following the 12-byte message header)

**Data follows at byte 100+**

### Field Details and Scaling

#### azimuth_angle and elevation_angle
- **Scale Factor:** 180 / (4096 * 8.0) = 0.00549316...
- **Formula:** `angle_degrees = raw_value * (180.0 / 32768.0)`
- **Range:** 0 to 32767 for 0° to ~180°

Example:
```python
azimuth_degrees = azimuth_angle * (180.0 / 32768.0)
elevation_degrees = elevation_angle * (180.0 / 32768.0)
```

#### unambig_range
- **Units:** Tenths of kilometers
- **Conversion:** `unambig_range_meters = unambig_range * 100.0`
- **Signed value:** Can be negative in some edge cases

#### sur_range_first and doppler_range_first
- **Units:** Meters
- **Typical values:**
  - Surveillance (REF): 2125 meters
  - Doppler (VEL, SW): 0 to 2000 meters
- **Special handling:** `doppler_range_first` may be negative (stored as unsigned, requires sign correction if > 2^15)

#### sur_range_step and doppler_range_step
- **Units:** Meters
- **Typical values:**
  - Surveillance: 1000 meters (1 km)
  - Doppler: 250 meters

#### Data Pointers
- **sur_pointer:** Offset from start of Message 1 header to REF data
- **vel_pointer:** Offset to VEL data (0 if not present)
- **width_pointer:** Offset to SW data (0 if not present)
- **Value 0:** Indicates data type not present in this radial

#### doppler_resolution
- **Values:**
  - 2 = 0.5 m/s resolution
  - 4 = 1.0 m/s resolution
- **Affects velocity scale factor (see Data Encoding section)**

#### nyquist_vel
- **Scale Factor:** 0.01
- **Formula:** `nyquist_velocity_ms = nyquist_vel * 0.01`
- **Units:** Meters per second

### Data Layout

Following the 100-byte header, moment data is stored sequentially:

```
[Message Header: 12 bytes]
[Message 1 Header: 100 bytes]
[Reflectivity Data: sur_nbins bytes]     ← At offset sur_pointer
[Velocity Data: doppler_nbins bytes]     ← At offset vel_pointer
[Spectrum Width Data: doppler_nbins bytes] ← At offset width_pointer
[Padding to reach 2432 bytes]
```

### Data Encoding (Message 1)

All moment data in Message Type 1 uses 8-bit unsigned integers (CODE1).

#### Reflectivity (REF)
- **Scale:** 2.0
- **Offset:** 66.0
- **Formula:** `value_dBZ = (raw_value - 66.0) / 2.0`
- **Range:** -32 dBZ to ~95 dBZ
- **Special values:**
  - 0 = Below threshold
  - 1 = Range folded

#### Velocity (VEL)
- **Scale:** 2.0 (or 1.0 if `doppler_resolution == 4`)
- **Offset:** 129.0
- **Formula:** `value_ms = (raw_value - 129.0) / scale`
- **Range:** -63.5 to +63.5 m/s (scale=2.0)
- **Special values:**
  - 0 = Below threshold
  - 1 = Range folded

#### Spectrum Width (SW)
- **Scale:** 2.0
- **Offset:** 129.0
- **Formula:** `value_ms = (raw_value - 129.0) / 2.0`
- **Range:** -63.5 to +63.5 m/s
- **Special values:**
  - 0 = Below threshold
  - 1 = Range folded

---

## 9. Message Type 5: Volume Coverage Pattern

Message Type 5 contains Volume Coverage Pattern (VCP) information and elevation cut parameters.

**Reference:** Table XI, ICD 2620002M, pages 3-51 to 3-54

### Purpose

- Defines the scanning strategy for the volume
- Provides target elevation angles
- Specifies PRF (Pulse Repetition Frequency) and other scan parameters
- One Message Type 5 per volume (typically the first message)

### Message 5 Header

| Byte Offset | Field               | Type  | Description                                  |
|-------------|---------------------|-------|----------------------------------------------|
| 0-1         | msg_size            | INT2  | Message size in halfwords                    |
| 2-3         | pattern_type        | CODE2 | Pattern type                                 |
| 4-5         | pattern_number      | INT2  | VCP number (e.g., 12, 212, 215)              |
| 6-7         | num_cuts            | INT2  | Number of elevation cuts                     |
| 8-9         | clutter_map_group   | INT2  | Clutter map group number                     |
| 10          | doppler_vel_res     | CODE1 | Doppler velocity resolution (2=0.5°, 4=1.0°) |
| 11          | pulse_width         | CODE1 | Pulse width (2=short, 4=long)                |
| 12-21       | spare               | 10s   | Spare bytes (5 halfwords)                    |

**Total Size:** 22 bytes (following the 12-byte message header)

**Followed by num_cuts elevation parameter blocks**

### VCP Numbers

Common Volume Coverage Patterns:

| VCP | Description                           | Elevations | Characteristics              |
|-----|---------------------------------------|------------|------------------------------|
| 11  | Clear Air (short range)               | 14         | Low PRF, shallow scans       |
| 12  | Clear Air (full range)                | 14         | Low PRF                      |
| 21  | Precipitation/Severe (long range)     | 9          | High PRF                     |
| 31  | Precipitation (short range)           | 5          | Fast update                  |
| 32  | Precipitation (full range)            | 9          | Standard precip              |
| 121 | Clear Air (SAILS)                     | 14         | Supplemental low-level scan  |
| 212 | Severe/Tornado (SAILS)                | 9          | Multiple low-level scans     |
| 215 | Long Range (MESO-SAILS)               | 9          | Enhanced mesocyclone detect  |

### Elevation Cut Parameters

Each elevation cut has a 48-byte parameter block:

**Reference:** Table XI-A, ICD 2620002M

| Byte Offset | Field                  | Type  | Description                              |
|-------------|------------------------|-------|------------------------------------------|
| 0-1         | elevation_angle        | CODE2 | Target elevation angle (scaled)          |
| 2           | channel_config         | CODE1 | Channel configuration                    |
| 3           | waveform_type          | CODE1 | Waveform type                            |
| 4           | super_resolution       | CODE1 | Super resolution flags                   |
| 5           | prf_number             | INT1  | PRF number                               |
| 6-7         | prf_pulse_count        | INT2  | Pulse count for this PRF                 |
| 8-9         | azimuth_rate           | CODE2 | Azimuth rate (degrees/second, scaled)    |
| 10-11       | ref_thresh             | SINT2 | Reflectivity threshold (dBZ * 10)        |
| 12-13       | vel_thresh             | SINT2 | Velocity threshold (m/s * 10)            |
| 14-15       | sw_thresh              | SINT2 | Spectrum width threshold (m/s * 10)      |
| 16-17       | zdr_thres              | SINT2 | Differential reflectivity threshold      |
| 18-19       | phi_thres              | SINT2 | Differential phase threshold             |
| 20-21       | rho_thres              | SINT2 | Correlation coefficient threshold        |
| 22-23       | edge_angle_1           | CODE2 | Sector edge angle 1                      |
| 24-25       | dop_prf_num_1          | INT2  | Doppler PRF number for sector 1          |
| 26-27       | dop_prf_pulse_count_1  | INT2  | Doppler PRF pulse count sector 1         |
| 28-29       | spare_1                | 2s    | Spare                                    |
| 30-31       | edge_angle_2           | CODE2 | Sector edge angle 2                      |
| 32-33       | dop_prf_num_2          | INT2  | Doppler PRF number for sector 2          |
| 34-35       | dop_prf_pulse_count_2  | INT2  | Doppler PRF pulse count sector 2         |
| 36-37       | spare_2                | 2s    | Spare                                    |
| 38-39       | edge_angle_3           | CODE2 | Sector edge angle 3                      |
| 40-41       | dop_prf_num_3          | INT2  | Doppler PRF number for sector 3          |
| 42-43       | dop_prf_pulse_count_3  | INT2  | Doppler PRF pulse count sector 3         |
| 44-45       | spare_3                | 2s    | Spare                                    |

**Total Size per Elevation:** 48 bytes (46 bytes + 2 spare)

### Elevation Angle Scaling

**Scale Factor:** 360.0 / 65536.0 = 0.00549316...

**Formula:**
```python
elevation_degrees = elevation_angle * (360.0 / 65536.0)
```

**Example:**
- Raw value: 2842
- Scaled: 2842 * (360.0 / 65536.0) = 0.492°

### Super Resolution Flags

The `super_resolution` field contains bit flags:

| Bit | Meaning                                      |
|-----|----------------------------------------------|
| 0   | Reflectivity super resolution enabled (0.5°) |
| 1   | Velocity super resolution enabled (0.5°)     |
| 2   | Spectrum width super resolution enabled      |
| 3   | Dual PRF enabled                             |
| 4-7 | Reserved                                     |

---

## 10. Message Type 29: Data Moment Messages

Message Type 29 is a variable-length message format that can exceed the standard 2432-byte record size.

**Status:** Recognized but not fully parsed by Py-ART

### Variable Length Encoding

Unlike other message types, Message 29 can be larger than one record:

```python
if msg_header['size'] == 65535:
    # Extended size encoding
    actual_size = (msg_header['segments'] << 16) | msg_header['seg_num']
else:
    actual_size = msg_header['size'] * 2
```

### Usage

- Introduced for large dual-polarization moment data
- Can contain multiple moment types in a single message
- Less common in modern files (Message Type 31 preferred)

---

## 11. Data Blocks

Message Type 31 uses a flexible data block structure. Each data block begins with a 4-byte identifier.

### Block Identifier Format

| Byte | Field       | Description                          |
|------|-------------|--------------------------------------|
| 0    | block_type  | Always 'R' (0x52) or 'D' (0x44)      |
| 1-3  | data_name   | 3-character ASCII name               |

### Block Types

| Name | Description                    | Location            |
|------|--------------------------------|---------------------|
| VOL  | Volume Data Constant           | First radial only   |
| ELV  | Elevation Data Constant        | First radial of cut |
| RAD  | Radial Data Constant           | Every radial        |
| REF  | Reflectivity moment data       | As collected        |
| VEL  | Velocity moment data           | As collected        |
| SW   | Spectrum Width moment data     | As collected        |
| ZDR  | Differential Reflectivity      | As collected        |
| PHI  | Differential Phase             | As collected        |
| RHO  | Correlation Coefficient        | As collected        |
| CFP  | Clutter Filter Power           | As collected        |

---

### VOL: Volume Data Constant Block

Contains volume-level metadata and calibration information.

**Reference:** Table XVII-E, ICD 2620002M, page 3-92

| Byte Offset | Field            | Type  | Description                                |
|-------------|------------------|-------|--------------------------------------------|
| 0           | block_type       | 1s    | 'R' (0x52)                                 |
| 1-3         | data_name        | 3s    | "VOL"                                      |
| 4-5         | lrtup            | INT2  | Size of block in bytes                     |
| 6           | version_major    | INT1  | Major version number                       |
| 7           | version_minor    | INT1  | Minor version number                       |
| 8-11        | lat              | REAL4 | Latitude in degrees (negative = South)     |
| 12-15       | lon              | REAL4 | Longitude in degrees (negative = West)     |
| 16-17       | height           | SINT2 | Site height above MSL in meters            |
| 18-19       | feedhorn_height  | INT2  | Feedhorn height above ground in meters     |
| 20-23       | refl_calib       | REAL4 | Reflectivity calibration constant (dB)     |
| 24-27       | power_h          | REAL4 | Horizontal channel power (dBm)             |
| 28-31       | power_v          | REAL4 | Vertical channel power (dBm)               |
| 32-35       | diff_refl_calib  | REAL4 | Differential reflectivity calibration (dB) |
| 36-39       | init_phase       | REAL4 | Initial system differential phase (degrees)|
| 40-41       | vcp              | INT2  | Volume Coverage Pattern number             |
| 42-43       | spare            | 2s    | Spare bytes                                |

**Total Size:** 44 bytes

### Field Details

#### lat and lon
- IEEE 754 single-precision floating point
- Standard geographic coordinates
- North/East positive, South/West negative
- Example: KATX radar
  - Latitude: 48.19°N (48.19)
  - Longitude: 122.50°W (-122.50)

#### height and feedhorn_height
- Combined to get total antenna height above MSL
- `antenna_height_msl = height + feedhorn_height`
- Used for beam height calculations

#### Calibration Constants
- `refl_calib`: System reflectivity calibration offset
- `diff_refl_calib`: ZDR calibration offset
- `init_phase`: System differential phase offset
- Applied during Level II to Level III processing

---

### ELV: Elevation Data Constant Block

Contains elevation-specific metadata.

**Reference:** Table XVII-F, ICD 2620002M, page 3-93

| Byte Offset | Field        | Type  | Description                           |
|-------------|--------------|-------|---------------------------------------|
| 0           | block_type   | 1s    | 'R' (0x52)                            |
| 1-3         | data_name    | 3s    | "ELV"                                 |
| 4-5         | lrtup        | INT2  | Size of block in bytes                |
| 6-7         | atmos        | SINT2 | Atmospheric attenuation factor        |
| 8-11        | refl_calib   | REAL4 | Elevation-specific reflectivity calib |

**Total Size:** 12 bytes

---

### RAD: Radial Data Constant Block

Contains radial-specific metadata (per beam).

**Reference:** Table XVII-H, ICD 2620002M, page 3-93

| Byte Offset | Field          | Type  | Description                               |
|-------------|----------------|-------|-------------------------------------------|
| 0           | block_type     | 1s    | 'R' (0x52)                                |
| 1-3         | data_name      | 3s    | "RAD"                                     |
| 4-5         | lrtup          | INT2  | Size of block in bytes                    |
| 6-7         | unambig_range  | SINT2 | Unambiguous range (tenths of km)          |
| 8-11        | noise_h        | REAL4 | Horizontal channel noise power (dBm)      |
| 12-15       | noise_v        | REAL4 | Vertical channel noise power (dBm)        |
| 16-17       | nyquist_vel    | SINT2 | Nyquist velocity (cm/s)                   |
| 18-19       | spare          | 2s    | Spare bytes                               |

**Total Size:** 20 bytes

### Field Details

#### unambig_range
- **Units:** Tenths of kilometers
- **Conversion:** `range_meters = unambig_range * 100.0`
- **Typical values:** 1500 to 3000 (150 to 300 km)

#### nyquist_vel
- **Units:** Centimeters per second
- **Conversion:** `nyquist_ms = nyquist_vel * 0.01`
- **Typical values:** 1000 to 3000 (10 to 30 m/s)

---

### Generic Data Moment Block

Used for all moment data types (REF, VEL, SW, ZDR, PHI, RHO, CFP).

**Reference:** Table XVII-B, ICD 2620002M, pages 3-90 to 3-91

| Byte Offset | Field       | Type  | Description                                |
|-------------|-------------|-------|--------------------------------------------|
| 0           | block_type  | 1s    | 'D' (0x44)                                 |
| 1-3         | data_name   | 3s    | Moment name (e.g., "REF", "VEL")           |
| 4-7         | reserved    | INT4  | Reserved (set to 0)                        |
| 8-9         | ngates      | INT2  | Number of data gates                       |
| 10-11       | first_gate  | SINT2 | Range to first gate (meters)               |
| 12-13       | gate_spacing| SINT2 | Spacing between gates (meters)             |
| 14-15       | thresh      | SINT2 | RSSI threshold (dB * 10)                   |
| 16-17       | snr_thres   | SINT2 | SNR threshold (dB * 10)                    |
| 18          | flags       | CODE1 | Control flags                              |
| 19          | word_size   | INT1  | Word size in bits (8 or 16)                |
| 20-23       | scale       | REAL4 | Scale divisor                              |
| 24-27       | offset      | REAL4 | Scale offset (additive)                    |

**Header Size:** 28 bytes

**Followed by:** `ngates * (word_size/8)` bytes of moment data

### Field Details

#### ngates
- Number of range gates (bins) in this moment
- Varies by moment and scan
- Typical values: 240 to 1832

#### first_gate
- Range to center of first gate in meters
- Common values:
  - REF: 2125 meters
  - VEL: 0 to 2000 meters
  - Dual-pol: varies by moment

#### gate_spacing
- Distance between gate centers in meters
- Common values:
  - 250 meters (high resolution)
  - 300 meters (super resolution)
  - 1000 meters (legacy resolution)

#### word_size
- 8 = 8-bit unsigned integers (1 byte per gate)
- 16 = 16-bit unsigned integers (2 bytes per gate)

#### scale and offset
- Used to convert raw values to physical units
- **Formula:** `value = (raw_value - offset) / scale`
- See section 13 for specific moment values

#### flags
- Bit flags for data processing
- Bit 0: Recombined azimuthal radials
- Bit 1: Super resolution data
- Other bits reserved

### Data Array

Immediately following the 28-byte header:

- **8-bit data:** `ngates` bytes, big-endian unsigned ('>u1')
- **16-bit data:** `ngates * 2` bytes, big-endian unsigned ('>u2')

**Special values:**
- 0 = Below threshold
- 1 = Range folded or missing data

---

## 12. Radar Moments

NEXRAD Level II files contain up to 7 radar moment data types.

### Supported Moments

| Code | Name                        | Units   | Availability        |
|------|-----------------------------|---------|---------------------|
| REF  | Reflectivity                | dBZ     | All files           |
| VEL  | Doppler Velocity            | m/s     | All files           |
| SW   | Spectrum Width              | m/s     | All files           |
| ZDR  | Differential Reflectivity   | dB      | Dual-pol (2013+)    |
| PHI  | Differential Phase          | degrees | Dual-pol (2013+)    |
| RHO  | Correlation Coefficient     | ratio   | Dual-pol (2013+)    |
| CFP  | Clutter Filter Power        | dB      | Some recent files   |

### Moment Characteristics

#### REF: Reflectivity
- **Description:** Radar reflectivity factor
- **Range:** -32 to 95 dBZ (typical)
- **Resolution:** 0.5 dB
- **Gate Spacing:** 250m or 1000m
- **Applications:** Precipitation intensity, hail detection

#### VEL: Velocity
- **Description:** Radial component of wind velocity
- **Range:** ±Nyquist velocity (typically ±10 to ±30 m/s)
- **Resolution:** 0.5 m/s
- **Gate Spacing:** 250m
- **Sign Convention:** Positive = away from radar, Negative = toward radar
- **Applications:** Wind shear, rotation detection

#### SW: Spectrum Width
- **Description:** Variance of velocities within sample volume
- **Range:** 0 to ~20 m/s
- **Resolution:** 0.5 m/s
- **Gate Spacing:** 250m
- **Applications:** Turbulence, data quality indication

#### ZDR: Differential Reflectivity
- **Description:** Ratio of horizontal to vertical reflectivity
- **Range:** -7.9 to +7.9 dB (typical)
- **Resolution:** 0.0625 dB (16-bit) or 0.5 dB (8-bit)
- **Gate Spacing:** 250m
- **Applications:** Hydrometeor classification, drop size distribution

#### PHI: Differential Phase
- **Description:** Phase shift between H and V polarization
- **Range:** 0° to 360°
- **Resolution:** ~0.35° (16-bit)
- **Gate Spacing:** 250m
- **Applications:** Rainfall rate estimation, attenuation correction

#### RHO: Correlation Coefficient
- **Description:** Correlation between H and V returns
- **Range:** 0.0 to 1.0
- **Resolution:** ~0.004 (16-bit)
- **Gate Spacing:** 250m
- **Applications:** Hydrometeor classification, clutter identification

#### CFP: Clutter Filter Power
- **Description:** Power removed by clutter filter
- **Range:** Similar to REF
- **Resolution:** Varies
- **Gate Spacing:** Varies
- **Applications:** Clutter analysis, data quality

### Moment Availability by Message Type

| Moment | Message Type 1 | Message Type 31 |
|--------|----------------|-----------------|
| REF    | ✓              | ✓               |
| VEL    | ✓              | ✓               |
| SW     | ✓              | ✓               |
| ZDR    | ✗              | ✓               |
| PHI    | ✗              | ✓               |
| RHO    | ✗              | ✓               |
| CFP    | ✗              | ✓               |

---

## 13. Data Encoding and Scaling

Moment data is stored as scaled integers and must be converted to physical units.

### General Conversion Formula

For Message Type 31:
```
physical_value = (raw_value - offset) / scale
```

For Message Type 1:
```
physical_value = (raw_value - offset) / scale
```

### Masking Rules

Values should be masked (treated as missing) when:
- `raw_value == 0` (below threshold)
- `raw_value == 1` (range folded or missing)

### Message Type 31 Scaling Parameters

Typical scale and offset values from operational radars:

#### REF (Reflectivity)
- **8-bit:**
  - offset: 2.0
  - scale: 2.0
  - Formula: `dBZ = (raw - 2) / 2`
  - Example: raw=87 → dBZ = (87-2)/2 = 42.5

- **16-bit:**
  - offset: 2.0
  - scale: 10.0
  - Formula: `dBZ = (raw - 2) / 10`

#### VEL (Velocity)
- **8-bit:**
  - offset: 2.0
  - scale: 2.0
  - Formula: `m/s = (raw - 2) / 2`

- **16-bit:**
  - offset: 2.0
  - scale: 10.0
  - Formula: `m/s = (raw - 2) / 10`

#### SW (Spectrum Width)
- **8-bit:**
  - offset: 2.0
  - scale: 2.0
  - Formula: `m/s = (raw - 2) / 2`

#### ZDR (Differential Reflectivity)
- **8-bit:**
  - offset: 128.0
  - scale: 16.0
  - Formula: `dB = (raw - 128) / 16`
  - Example: raw=2 → dB = (2-128)/16 = -7.875

- **16-bit:**
  - offset: 32768.0
  - scale: 2048.0
  - Formula: `dB = (raw - 32768) / 2048`

#### PHI (Differential Phase)
- **16-bit:**
  - offset: 2.0
  - scale: 2.8444
  - Formula: `degrees = (raw - 2) / 2.8444`
  - Range: 0° to 360°
  - Example: raw=722 → degrees = (722-2)/2.8444 ≈ 253°

#### RHO (Correlation Coefficient)
- **8-bit:**
  - offset: 2.0
  - scale: 300.0
  - Formula: `ratio = (raw - 2) / 300`
  - Range: 0.0 to 1.0
  - Example: raw=146 → ratio = (146-2)/300 = 0.48

- **16-bit:**
  - offset: 2.0
  - scale: 65535.0
  - Formula: `ratio = (raw - 2) / 65535`

### Message Type 1 Scaling Parameters

Fixed scaling for legacy format:

| Moment | Offset | Scale | Formula                    |
|--------|--------|-------|----------------------------|
| REF    | 66.0   | 2.0   | `dBZ = (raw - 66) / 2`     |
| VEL    | 129.0  | 2.0*  | `m/s = (raw - 129) / scale`|
| SW     | 129.0  | 2.0   | `m/s = (raw - 129) / 2`    |

*VEL scale is 1.0 if `doppler_resolution == 4`

### Data Type Determination

```python
def get_data_type(msg, moment):
    if msg['header']['type'] == 31:
        word_size = msg[moment]['word_size']
        if word_size == 16:
            return '>u2'  # Big-endian 16-bit unsigned
        elif word_size == 8:
            return '>u1'  # Big-endian 8-bit unsigned
    elif msg['header']['type'] == 1:
        return '>u1'  # Always 8-bit for Message Type 1
```

---

## 14. Historical Format Variations

NEXRAD Level II format has evolved over 30+ years of operation.

### Timeline of Major Changes

#### 1990s: Original Format
- **Message Type:** Type 1 only
- **Moments:** REF, VEL, SW
- **Resolution:** 1km (REF), 250m (VEL/SW)
- **Angles:** Integer-encoded, lower precision
- **Location:** Not in file (station lookup required)

#### Early 2000s: Super Resolution Introduction
- **Message Type:** Type 31 introduced
- **Moments:** REF, VEL, SW
- **Resolution:** 250m (all moments)
- **Angles:** Floating-point, high precision
- **Location:** Included in VOL block

#### 2012-2013: Dual-Polarization Upgrade
- **Moments Added:** ZDR, PHI, RHO, CFP
- **Network Upgrade:** All NEXRAD sites upgraded
- **Timeline:**
  - First sites: January 2011 (KOUN, KCRI test radars)
  - Network rollout: 2011-2013
  - Completion: May 2013

#### 2014-Present: Enhanced VCPs
- **VCP 212:** SAILS (Supplemental Adaptive Intra-Volume Low-Level Scan)
- **VCP 215:** MESO-SAILS
- **VCP 35:** MRLE (Multiple Elevation Scan)

### Legacy File Characteristics

#### Pre-2000 Files
- Extension: May use ".raw" or ".RAW"
- Compression: Usually uncompressed
- Size: Smaller (~10-30 MB per volume)
- Message Type: Type 1 exclusively
- CTM header: Present with `b"\x09\x80"` marker

#### 2000-2012 Files
- Extension: ".ar2v"
- Compression: BZ2 common
- Size: Medium (~20-50 MB compressed)
- Message Type: Primarily Type 31, some Type 1 for compatibility
- Super resolution: Present in some files

#### 2013+ Files
- Extension: ".ar2v"
- Compression: BZ2 standard
- Size: Larger (~30-70 MB compressed)
- Message Type: Type 31 exclusively
- Dual-pol: All moments available
- Super resolution: Standard

### Identifying File Era

```python
def identify_file_era(nfile):
    if nfile._msg_type == '1':
        return 'Pre-2000 (Legacy)'

    # Check for dual-pol moments
    first_msg = nfile.radial_records[0]
    has_dual_pol = any(m in first_msg for m in ['ZDR', 'PHI', 'RHO'])

    if has_dual_pol:
        return '2013+ (Dual-Polarization)'
    else:
        return '2000-2012 (Super Resolution)'
```

### Compatibility Considerations

When processing historical data:

1. **Location Data:** Pre-2000 files require station lookup
2. **Angle Precision:** Apply appropriate scaling factors
3. **Moment Availability:** Check before accessing dual-pol moments
4. **Gate Spacing:** May vary (250m, 300m, 1000m)
5. **VCP Information:** May be absent in very old files

---

## 15. Complete Structure Reference

### Data Type Quick Reference

```
CODE1  = 'B'    # 1-byte unsigned
CODE2  = 'H'    # 2-byte unsigned
INT1   = 'B'    # 1-byte unsigned integer
INT2   = 'H'    # 2-byte unsigned integer
INT4   = 'I'    # 4-byte unsigned integer
REAL4  = 'f'    # 4-byte float
REAL8  = 'd'    # 8-byte double
SINT1  = 'b'    # 1-byte signed integer
SINT2  = 'h'    # 2-byte signed integer
SINT4  = 'i'    # 4-byte signed integer
```

### Constants

```
RECORD_SIZE = 2432              # Standard record size
COMPRESSION_RECORD_SIZE = 12    # Compression header size
CONTROL_WORD_SIZE = 4           # BZ2 block control word
VOLUME_HEADER_SIZE = 24         # Volume header size
MSG_HEADER_SIZE = 12            # Message header size
```

### Complete Structure Definitions

#### VOLUME_HEADER (24 bytes)
```
Offset | Field     | Type | Size | Description
-------|-----------|------|------|---------------------------
0      | tape      | 9s   | 9    | Volume identifier
9      | extension | 3s   | 3    | Extension number
12     | date      | INT4 | 4    | Julian date
16     | time      | INT4 | 4    | Milliseconds since midnight
20     | icao      | 4s   | 4    | ICAO identifier
```

#### MSG_HEADER (12 bytes)
```
Offset | Field    | Type | Size | Description
-------|----------|------|------|---------------------------
0      | size     | INT2 | 2    | Message size (halfwords)
2      | channels | INT1 | 1    | RDA channel
3      | type     | INT1 | 1    | Message type
4      | seq_id   | INT2 | 2    | Sequence number
6      | date     | INT2 | 2    | Julian date
8      | ms       | INT4 | 4    | Milliseconds
12     | segments | INT2 | 2    | Number of segments
14     | seg_num  | INT2 | 2    | Segment number
```

#### MSG_31 Header (72 bytes)
```
Offset | Field              | Type  | Size | Description
-------|-------------------|-------|------|---------------------------
0      | id                | 4s    | 4    | Message ID
4      | collect_ms        | INT4  | 4    | Collection time (ms)
8      | collect_date      | INT2  | 2    | Collection date
10     | azimuth_number    | INT2  | 2    | Radial number
12     | azimuth_angle     | REAL4 | 4    | Azimuth angle (degrees)
16     | compress_flag     | CODE1 | 1    | Compression flag
17     | spare_0           | INT1  | 1    | Spare
18     | radial_length     | INT2  | 2    | Radial length (bytes)
20     | azimuth_resolution| CODE1 | 1    | Azimuth spacing
21     | radial_spacing    | CODE1 | 1    | Radial spacing
22     | elevation_number  | INT1  | 1    | Elevation number
23     | cut_sector        | INT1  | 1    | Cut sector
24     | elevation_angle   | REAL4 | 4    | Elevation angle (degrees)
28     | radial_blanking   | CODE1 | 1    | Blanking status
29     | azimuth_mode      | SINT1 | 1    | Azimuth mode
30     | block_count       | INT2  | 2    | Number of blocks
32     | block_pointer_1   | INT4  | 4    | VOL block offset
36     | block_pointer_2   | INT4  | 4    | ELV block offset
40     | block_pointer_3   | INT4  | 4    | RAD block offset
44     | block_pointer_4   | INT4  | 4    | Moment 1 offset
48     | block_pointer_5   | INT4  | 4    | Moment 2 offset
52     | block_pointer_6   | INT4  | 4    | Moment 3 offset
56     | block_pointer_7   | INT4  | 4    | Moment 4 offset
60     | block_pointer_8   | INT4  | 4    | Moment 5 offset
64     | block_pointer_9   | INT4  | 4    | Moment 6 offset
68     | block_pointer_10  | INT4  | 4    | Moment 7 offset
```

#### MSG_1 Header (100 bytes)
```
Offset | Field                | Type  | Size | Description
-------|---------------------|-------|------|---------------------------
0      | collect_ms          | INT4  | 4    | Collection time (ms)
4      | collect_date        | INT2  | 2    | Collection date
6      | unambig_range       | SINT2 | 2    | Unambiguous range
8      | azimuth_angle       | CODE2 | 2    | Azimuth angle (scaled)
10     | azimuth_number      | INT2  | 2    | Radial number
12     | radial_status       | CODE2 | 2    | Status flags
14     | elevation_angle     | INT2  | 2    | Elevation angle (scaled)
16     | elevation_number    | INT2  | 2    | Elevation number
18     | sur_range_first     | CODE2 | 2    | REF first gate (m)
20     | doppler_range_first | CODE2 | 2    | VEL/SW first gate (m)
22     | sur_range_step      | CODE2 | 2    | REF gate spacing (m)
24     | doppler_range_step  | CODE2 | 2    | VEL/SW gate spacing (m)
26     | sur_nbins           | INT2  | 2    | REF gate count
28     | doppler_nbins       | INT2  | 2    | VEL/SW gate count
30     | cut_sector_num      | INT2  | 2    | Cut sector
32     | calib_const         | REAL4 | 4    | Calibration constant
36     | sur_pointer         | INT2  | 2    | REF data offset
38     | vel_pointer         | INT2  | 2    | VEL data offset
40     | width_pointer       | INT2  | 2    | SW data offset
42     | doppler_resolution  | CODE2 | 2    | VEL resolution
44     | vcp                 | INT2  | 2    | VCP number
46     | spare_1             | 8s    | 8    | Spare
54     | spare_2             | 2s    | 2    | Spare
56     | spare_3             | 2s    | 2    | Spare
58     | spare_4             | 2s    | 2    | Spare
60     | nyquist_vel         | SINT2 | 2    | Nyquist velocity
62     | atmos_attenuation   | SINT2 | 2    | Atmos attenuation
64     | threshold           | SINT2 | 2    | Threshold
66     | spot_blank_status   | INT2  | 2    | Spot blanking
68     | spare_5             | 32s   | 32   | Spare
```

#### MSG_5 Header (22 bytes)
```
Offset | Field             | Type  | Size | Description
-------|------------------|-------|------|---------------------------
0      | msg_size         | INT2  | 2    | Message size
2      | pattern_type     | CODE2 | 2    | Pattern type
4      | pattern_number   | INT2  | 2    | VCP number
6      | num_cuts         | INT2  | 2    | Number of cuts
8      | clutter_map_group| INT2  | 2    | Clutter map
10     | doppler_vel_res  | CODE1 | 1    | Velocity resolution
11     | pulse_width      | CODE1 | 1    | Pulse width
12     | spare            | 10s   | 10   | Spare
```

#### MSG_5_ELEV (48 bytes per elevation)
```
Offset | Field                 | Type  | Size | Description
-------|-----------------------|-------|------|---------------------------
0      | elevation_angle       | CODE2 | 2    | Target elevation
2      | channel_config        | CODE1 | 1    | Channel config
3      | waveform_type         | CODE1 | 1    | Waveform
4      | super_resolution      | CODE1 | 1    | Super-res flags
5      | prf_number            | INT1  | 1    | PRF number
6      | prf_pulse_count       | INT2  | 2    | Pulse count
8      | azimuth_rate          | CODE2 | 2    | Azimuth rate
10     | ref_thresh            | SINT2 | 2    | REF threshold
12     | vel_thresh            | SINT2 | 2    | VEL threshold
14     | sw_thresh             | SINT2 | 2    | SW threshold
16     | zdr_thres             | SINT2 | 2    | ZDR threshold
18     | phi_thres             | SINT2 | 2    | PHI threshold
20     | rho_thres             | SINT2 | 2    | RHO threshold
22     | edge_angle_1          | CODE2 | 2    | Sector edge 1
24     | dop_prf_num_1         | INT2  | 2    | Doppler PRF 1
26     | dop_prf_pulse_count_1 | INT2  | 2    | Pulse count 1
28     | spare_1               | 2s    | 2    | Spare
30     | edge_angle_2          | CODE2 | 2    | Sector edge 2
32     | dop_prf_num_2         | INT2  | 2    | Doppler PRF 2
34     | dop_prf_pulse_count_2 | INT2  | 2    | Pulse count 2
36     | spare_2               | 2s    | 2    | Spare
38     | edge_angle_3          | CODE2 | 2    | Sector edge 3
40     | dop_prf_num_3         | INT2  | 2    | Doppler PRF 3
42     | dop_prf_pulse_count_3 | INT2  | 2    | Pulse count 3
44     | spare_3               | 2s    | 2    | Spare
```

#### VOLUME_DATA_BLOCK (44 bytes)
```
Offset | Field           | Type  | Size | Description
-------|----------------|-------|------|---------------------------
0      | block_type     | 1s    | 1    | 'R'
1      | data_name      | 3s    | 3    | "VOL"
4      | lrtup          | INT2  | 2    | Block size
6      | version_major  | INT1  | 1    | Major version
7      | version_minor  | INT1  | 1    | Minor version
8      | lat            | REAL4 | 4    | Latitude (degrees)
12     | lon            | REAL4 | 4    | Longitude (degrees)
16     | height         | SINT2 | 2    | Site height (m MSL)
18     | feedhorn_height| INT2  | 2    | Feedhorn height (m)
20     | refl_calib     | REAL4 | 4    | REF calibration (dB)
24     | power_h        | REAL4 | 4    | H power (dBm)
28     | power_v        | REAL4 | 4    | V power (dBm)
32     | diff_refl_calib| REAL4 | 4    | ZDR calibration (dB)
36     | init_phase     | REAL4 | 4    | Initial phase (deg)
40     | vcp            | INT2  | 2    | VCP number
42     | spare          | 2s    | 2    | Spare
```

#### ELEVATION_DATA_BLOCK (12 bytes)
```
Offset | Field       | Type  | Size | Description
-------|------------|-------|------|---------------------------
0      | block_type | 1s    | 1    | 'R'
1      | data_name  | 3s    | 3    | "ELV"
4      | lrtup      | INT2  | 2    | Block size
6      | atmos      | SINT2 | 2    | Atmospheric attenuation
8      | refl_calib | REAL4 | 4    | Elevation REF calib (dB)
```

#### RADIAL_DATA_BLOCK (20 bytes)
```
Offset | Field         | Type  | Size | Description
-------|--------------|-------|------|---------------------------
0      | block_type   | 1s    | 1    | 'R'
1      | data_name    | 3s    | 3    | "RAD"
4      | lrtup        | INT2  | 2    | Block size
6      | unambig_range| SINT2 | 2    | Unambig range (0.1 km)
8      | noise_h      | REAL4 | 4    | H noise (dBm)
12     | noise_v      | REAL4 | 4    | V noise (dBm)
16     | nyquist_vel  | SINT2 | 2    | Nyquist velocity (cm/s)
18     | spare        | 2s    | 2    | Spare
```

#### GENERIC_DATA_BLOCK (28 bytes + data)
```
Offset | Field        | Type  | Size | Description
-------|-------------|-------|------|---------------------------
0      | block_type  | 1s    | 1    | 'D'
1      | data_name   | 3s    | 3    | Moment name
4      | reserved    | INT4  | 4    | Reserved (0)
8      | ngates      | INT2  | 2    | Number of gates
10     | first_gate  | SINT2 | 2    | First gate range (m)
12     | gate_spacing| SINT2 | 2    | Gate spacing (m)
14     | thresh      | SINT2 | 2    | RSSI threshold
16     | snr_thres   | SINT2 | 2    | SNR threshold
18     | flags       | CODE1 | 1    | Control flags
19     | word_size   | INT1  | 1    | Bits per gate (8/16)
20     | scale       | REAL4 | 4    | Scale divisor
24     | offset      | REAL4 | 4    | Scale offset
28     | [data]      | var   | var  | Gate data array
```

---

## Appendix A: Reading Algorithm Pseudocode

```
FUNCTION read_nexrad_level2(filename):
    // Open file
    file = open(filename, 'rb')

    // Read volume header
    vol_header = read_struct(file, VOLUME_HEADER, 24)

    // Read compression record
    comp_record = file.read(12)
    compression_type = comp_record[4:6]

    // Decompress if needed
    IF compression_type == b"BZ":
        data_buffer = decompress_bz2(file)
    ELSE:
        data_buffer = file.read()

    // Parse records
    records = []
    position = 0
    WHILE position < length(data_buffer):
        msg_header = read_struct(data_buffer, MSG_HEADER, position, 12)

        SWITCH msg_header.type:
            CASE 31:
                record = parse_message_31(data_buffer, position)
            CASE 1:
                record = parse_message_1(data_buffer, position)
            CASE 5:
                record = parse_message_5(data_buffer, position)
            DEFAULT:
                record = skip_message(data_buffer, position)

        records.append(record)
        position = position + RECORD_SIZE

    RETURN records

FUNCTION parse_message_31(buffer, position):
    msg31_header = read_struct(buffer, MSG_31, position+12, 72)

    data_blocks = {}
    FOR each block_pointer IN msg31_header.block_pointers:
        IF block_pointer > 0:
            block_pos = position + 12 + block_pointer
            block_name = buffer[block_pos+1:block_pos+4].decode()

            SWITCH block_name:
                CASE "VOL":
                    data_blocks["VOL"] = read_struct(buffer, VOL_BLOCK, block_pos)
                CASE "ELV":
                    data_blocks["ELV"] = read_struct(buffer, ELV_BLOCK, block_pos)
                CASE "RAD":
                    data_blocks["RAD"] = read_struct(buffer, RAD_BLOCK, block_pos)
                DEFAULT:  // Moment data
                    data_blocks[block_name] = parse_moment_data(buffer, block_pos)

    RETURN {header: msg31_header, blocks: data_blocks}

FUNCTION parse_moment_data(buffer, position):
    moment_header = read_struct(buffer, GENERIC_DATA_BLOCK, position, 28)
    data_start = position + 28

    IF moment_header.word_size == 16:
        data = read_array_uint16(buffer, data_start, moment_header.ngates)
    ELSE:
        data = read_array_uint8(buffer, data_start, moment_header.ngates)

    RETURN {header: moment_header, data: data}

FUNCTION convert_to_physical_units(raw_data, scale, offset):
    physical_data = (raw_data - offset) / scale
    mask = (raw_data == 0) OR (raw_data == 1)
    RETURN masked_array(physical_data, mask)
```

---

## Appendix B: References

### Official Documentation

1. **NOAA Interface Control Document 2620010E**
   - Title: "Interface Control Document for the Archive II/User"
   - RPG Build: 12.0
   - Coverage: Volume header, Message Type 1, Message Type 5

2. **NOAA Interface Control Document 2620002M**
   - Title: "Interface Control Document for the RDA/RPG"
   - Open Build: 13.0
   - Coverage: Message Type 31, data blocks, dual-polarization

3. **Federal Meteorological Handbook No. 11**
   - Title: "Doppler Radar Meteorological Observations"
   - Coverage: Operational procedures, VCP definitions

### Online Resources

4. **NOAA NEXRAD Level II Data**
   - URL: http://www.roc.noaa.gov/WSR88D/Level_II/Level2Info.aspx
   - Description: Official NEXRAD Level II information

5. **NOAA National Centers for Environmental Information**
   - URL: http://www.ncdc.noaa.gov/
   - Description: Historical NEXRAD data archive

6. **UCAR THREDDS Data Server**
   - URL: http://thredds.ucar.edu/thredds/catalog.html
   - Description: Real-time and recent NEXRAD data

7. **AWS NOAA NEXRAD on S3**
   - URL: https://registry.opendata.aws/noaa-nexrad/
   - Description: Cloud-based NEXRAD archive

### Software Implementations

8. **Py-ART (Python ARM Radar Toolkit)**
   - URL: https://github.com/ARM-DOE/pyart
   - Module: pyart.io.nexrad_level2
   - License: BSD 3-Clause

9. **MetPy**
   - URL: https://github.com/Unidata/MetPy
   - Description: Meteorological data parsing

10. **xradar**
    - URL: https://github.com/openradar/xradar
    - Description: Modern Xarray-based radar data toolkit

---

## Appendix C: Common Issues and Solutions

### Issue 1: Unknown Compression Record

**Problem:** File has unexpected bytes at compression record position.

**Solution:**
```python
compression_bytes = file.read(2)
if compression_bytes == b"BZ":
    # BZ2 compressed
    decompress()
elif compression_bytes in (b"\x00\x00", b"\x09\x80"):
    # Uncompressed
    read_directly()
else:
    raise IOError(f"Unknown compression: {compression_bytes.hex()}")
```

### Issue 2: Missing Location Data (Message Type 1)

**Problem:** Message Type 1 files don't contain lat/lon/alt.

**Solution:** Use ICAO identifier to lookup station location:
```python
from pyart.io.nexrad_common import get_nexrad_location
lat, lon, alt = get_nexrad_location(icao)
```

### Issue 3: Mixed Gate Spacing

**Problem:** Different moments have different gate spacings (250m vs 1000m).

**Solution:** Interpolate lower resolution to match higher resolution:
- Identify minimum gate spacing across all moments
- Create uniform range array
- Interpolate lower resolution data (4:1 or 2:1)

### Issue 4: Missing VCP Information

**Problem:** Very old files may lack Message Type 5.

**Solution:**
- Extract VCP number from Message 1 header if available
- Use default elevation angles
- Warn user about missing fixed angle data

### Issue 5: Incomplete Files

**Problem:** File truncated mid-record.

**Solution:**
```python
try:
    while position < buffer_length:
        if buffer_length - position < RECORD_SIZE:
            warnings.warn("Incomplete record at end of file")
            break
        record = parse_record(buffer, position)
        records.append(record)
        position += RECORD_SIZE
except struct.error:
    warnings.warn("Corrupted record encountered")
```

---

## Appendix D: Example Code

### Python: Complete File Reader

```python
import struct
import bz2
import numpy as np

class NEXRADLevel2Reader:
    def __init__(self, filename):
        self.filename = filename
        self.records = []
        self._read_file()

    def _read_file(self):
        with open(self.filename, 'rb') as f:
            # Volume header
            vol_header_bytes = f.read(24)
            self.volume_header = struct.unpack('>9s3sII4s', vol_header_bytes)

            # Compression record
            comp_record = f.read(12)
            comp_indicator = comp_record[4:6]

            # Get data buffer
            if comp_indicator == b'BZ':
                data = self._decompress_bz2(f)
            else:
                data = f.read()

            # Parse records
            pos = 0
            while pos < len(data):
                record, new_pos = self._parse_record(data, pos)
                self.records.append(record)
                pos = new_pos

    def _decompress_bz2(self, f):
        f.seek(0)
        cbuf = f.read()
        decompressor = bz2.BZ2Decompressor()
        skip = 28  # Volume header + control word
        buf = bytearray(decompressor.decompress(cbuf[skip:]))

        while len(decompressor.unused_data):
            cbuf = decompressor.unused_data
            decompressor = bz2.BZ2Decompressor()
            buf += decompressor.decompress(cbuf[4:])

        return buf[12:]  # Skip compression record

    def _parse_record(self, data, pos):
        # Message header
        msg_header = struct.unpack('>HBBHHHH', data[pos:pos+12])
        msg_type = msg_header[2]

        record = {'header': msg_header, 'type': msg_type}

        if msg_type == 31:
            self._parse_msg31(data, pos+12, record)
        elif msg_type == 1:
            self._parse_msg1(data, pos+12, record)
        elif msg_type == 5:
            self._parse_msg5(data, pos+12, record)

        return record, pos + 2432

    def _parse_msg31(self, data, pos, record):
        # Parse MSG31 header (simplified)
        fmt = '>4sIHHfBBHBBBBfBbH10I'
        header_data = struct.unpack(fmt, data[pos:pos+72])
        record['msg31_header'] = header_data

        # Parse data blocks using block pointers
        block_pointers = header_data[16:26]  # Last 10 fields
        for ptr in block_pointers:
            if ptr > 0:
                block_pos = pos + ptr
                block_name = data[block_pos+1:block_pos+4].decode('ascii')
                record[block_name] = self._parse_data_block(data, block_pos)

    def _parse_data_block(self, data, pos):
        # Read block header
        block_type = chr(data[pos])
        block_name = data[pos+1:pos+4].decode('ascii')

        if block_name in ['REF', 'VEL', 'SW', 'ZDR', 'PHI', 'RHO', 'CFP']:
            # Generic moment data block
            fmt = '>c3sIHhhhhBBff'
            header = struct.unpack(fmt, data[pos:pos+28])
            ngates = header[5]
            word_size = header[10]

            data_pos = pos + 28
            if word_size == 16:
                moment_data = np.frombuffer(
                    data[data_pos:data_pos+ngates*2], dtype='>u2')
            else:
                moment_data = np.frombuffer(
                    data[data_pos:data_pos+ngates], dtype='>u1')

            return {'header': header, 'data': moment_data}

        return {}

    def get_reflectivity(self, radial_idx):
        """Get reflectivity data for a specific radial."""
        record = self.records[radial_idx]
        if 'REF' not in record:
            return None

        ref_block = record['REF']
        raw_data = ref_block['data']
        scale = ref_block['header'][11]
        offset = ref_block['header'][12]

        # Convert to physical units
        physical = (raw_data.astype(float) - offset) / scale

        # Mask invalid values
        mask = (raw_data == 0) | (raw_data == 1)
        return np.ma.array(physical, mask=mask)

# Usage
reader = NEXRADLevel2Reader('KATX20130717_195024_V06')
print(f"ICAO: {reader.volume_header[4].decode()}")
print(f"Number of records: {len(reader.records)}")

# Get reflectivity from first radial
ref = reader.get_reflectivity(0)
if ref is not None:
    print(f"Reflectivity range: {ref.min():.1f} to {ref.max():.1f} dBZ")
```

---

## Document History

| Version | Date       | Author       | Changes                           |
|---------|------------|--------------|-----------------------------------|
| 1.0     | 2025-11-12 | Py-ART Team  | Initial comprehensive specification |

---

## License

This specification document is released under the BSD 3-Clause License, consistent with the Py-ART project.

Copyright (c) 2025, UChicago Argonne, LLC
All rights reserved.

---

**End of NEXRAD Level II Binary File Format Specification**
