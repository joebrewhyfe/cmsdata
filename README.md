
# Hyfe CMS Data Export Documentation

This repository documents the structure and semantics of data exported from the **Hyfe Cough Monitor System (CMS)**.

The CMS export contains **four CSV files**, each representing a different aspect of sensor monitoring data:

1. `sessions.csv` — monitoring session metadata  
2. `events.csv` — individual cough event timestamps  
3. `wear_charge.csv` — sensor wear status and charging state over time  
4. `app_version.csv` — firmware/application version used during monitoring periods  

These files share common identifiers allowing them to be joined for analysis.

---

# General Data Conventions

## Subject Identification

Each participant is uniquely identified using three columns:

| Column | Description | Format |
|---|---|---|
| `STUDYID` | Country identifier | X digit numeric |
| `CENTREID` | Site identifier | X digit numeric |
| `SUBJID` | Participant identifier | XX digit numeric |

Together these fields define a unique subject.

Recommended composite key:

```
(STUDYID, CENTREID, SUBJID)
```

---

## Time Formatting

All timestamps are provided in **ISO 8601 format**.

Two time representations are typically included:

| Column Suffix | Time Zone |
|---|---|
| `CL` | Local time (participant timezone) |
| `C` | UTC time |

Example:

```
2024-02-12T14:33:18
```


---

## Device Identification

| Column | Description | Format |
|---|---|---|
| `DEVID` | Unique device identifier | `H206_XXXXXX` (5–6 character suffix) |

Example:

```
H206_12ABCD
```

---

## Firmware Version

| Column | Description | Format |
|---|---|---|
| `FASENS` | Firmware version used during recording | `0.10.XX` |

---

# File Documentation

---

# 1. Sessions CSV

**File:** `sessions.csv`

This file describes **monitoring sessions**.

Each row corresponds to **one monitoring session for a participant**.

## Columns

| Column | Description | Format |
|---|---|---|
| `STUDYID` | Country identifier | X digit |
| `CENTREID` | Site identifier | X digit |
| `SUBJID` | Participant identifier | XX digit |
| `VISIT` | Name of the monitoring period | string |
| `FASTDTCL` | Session start time (local timezone) | ISO 8601 |
| `FAENDTCL` | Session end time (local timezone) | ISO 8601 |
| `FASTDTC` | Session start time (UTC) | ISO 8601 |
| `FAENDTC` | Session end time (UTC) | ISO 8601 |
| `FAORRES` | Total cough count detected during the session | integer |
| `FASENS` | Firmware version used during session | `0.10.XX` |
| `DEVID` | Device identifier used during session | `H206_XXXXXX` |

## Analytical Notes

- `FAORRES` represents the **aggregated cough count** across all events detected during the session.
- Session boundaries may not correspond exactly to **wear time**, which is described separately in the wear dataset.

---

# 2. Events CSV

**File:** `events.csv`

This file records **individual cough detection events**.

Each row represents **a single detected cough event**.

## Columns

| Column | Description | Format |
|---|---|---|
| `STUDYID` | Country identifier | X digit |
| `CENTREID` | Site identifier | X digit |
| `SUBJID` | Participant identifier | XX digit |
| `FADTCL` | Event timestamp (local timezone) | ISO 8601 |
| `FADTC` | Event timestamp (UTC) | ISO 8601 |
| `FACAT` | Event category | `"cough"` |
| `FASENS` | Firmware version | `0.10.XX` |
| `DEVID` | Device identifier | `H206_XXXXXX` |

## Analytical Notes

- Currently the only event category is **`cough`**.
- Researchers typically compute:
  - cough frequency
  - cough rate per hour
  - cough clustering
  - circadian cough patterns

Recommended analyses should use **UTC timestamps (`FADTC`)** to avoid timezone artifacts.

---

# 3. Wear Charge CSV

**File:** `wear_charge.csv`

This dataset describes **device wear status and charging status over time intervals**.

Each row represents a **time segment during which wear and charge state remain constant**.

## Columns

| Column | Description | Format |
|---|---|---|
| `STUDYID` | Country identifier | X digit |
| `CENTREID` | Site identifier | X digit |
| `SUBJID` | Participant identifier | XX digit |
| `VISIT` | Monitoring period name | string |
| `WEARSTAT` | Wear status | `YES` = worn, `NO` = not worn |
| `CHRGSTAT` | Charging status | `YES` = charging, `NO` = not charging |
| `FASTDTCL` | Start of interval (local time) | ISO 8601 |
| `FAENDTCL` | End of interval (local time) | ISO 8601 |
| `FASTDTC` | Start of interval (UTC) | ISO 8601 |
| `FAENDTC` | End of interval (UTC) | ISO 8601 |
| `FASENS` | Firmware version | `0.10.XX` |
| `DEVID` | Device identifier | `H206_XXXXXX` |

## Analytical Notes

Typical uses include:

- Calculating **valid monitoring time**
- Filtering cough events to **worn periods only**
- Estimating **device adherence**
- Identifying **charging-related downtime**

Example filter for valid monitoring:

```
WEARSTAT == "YES" AND CHRGSTAT == "NO"
```

---

# 4. App Version CSV

**File:** `app_version.csv`

This dataset records **which mobile application version was active during monitoring periods**.

Each row represents a **time interval during which a specific app version was used**.

## Columns

| Column | Description | Format |
|---|---|---|
| `STUDYID` | Country identifier | X digit |
| `CENTREID` | Site identifier | X digit |
| `SUBJID` | Participant identifier | XX digit |
| `APPVER` | Application version string | see format below |
| `FASTDTCL` | Start of interval (local time) | ISO 8601 |
| `FAENDTCL` | End of interval (local time) | ISO 8601 |
| `FASTDTC` | Start of interval (UTC) | ISO 8601 |
| `FAENDTC` | End of interval (UTC) | ISO 8601 |

## App Version Format

```
<a or i>cmc<version>
```

Where:

| Component | Meaning |
|---|---|
| `a` | Android |
| `i` | iOS |
| `cmc` | Cough Monitor Client |
| `<version>` | semantic version number |

Version format:

```
X.Y.Z
```

- `X` — major version
- `Y` — minor version
- `Z` — patch version

Example values:

```
acmc1.1.3
icmc1.1.3
```

---

# Contact

For questions about CMS data exports or interpretation of fields, contact the **Hyfe research team**.
