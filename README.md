# 💰 XTF – Transaction Filter Script

---

## 📌 Description

`xtf` is a shell script for processing and analyzing **financial transaction logs**.

It reads data from one or more log files (including `.gz` archives), applies filters,  
and executes a selected command to produce formatted output.

---

## ✨ Features

- 📂 Supports multiple input files (including `.gz`)
- 🔍 Filtering by:
  - date/time range (`-a`, `-b`)
  - currency (`-c`)
- 👤 User-based filtering
- 📊 Multiple commands:
  - `list`
  - `list-currency`
  - `status`
  - `profit`
- 🧾 Input validation (strict format checking)
- 🌍 Locale-independent numeric processing

---

## ⚙️ Requirements

- POSIX-compatible shell (`/bin/sh`)
- `awk`
- `sed`
- `sort`, `uniq`
- `gzip`

---

## 🚀 Usage

```bash
./xtf [OPTIONS] COMMAND USER FILE [FILE2 ...]
```

---

## 🔧 Options (Filters)

| Option | Description |
|--------|------------|
| `-a DATETIME` | Include records **after** given date (exclusive) |
| `-b DATETIME` | Include records **before** given date (exclusive) |
| `-c CURRENCY` | Filter by currency (can be used multiple times) |

### DATETIME format:

```plaintext
YYYY-MM-DD HH:MM:SS
```

---

## 📋 Commands

### `list`
Print all matching records for a user.

```bash
./xtf list alice data.log
```

---

### `list-currency`
Print unique currencies used by the user.

```bash
./xtf list-currency alice data.log
```

---

### `status`
Show account balance grouped by currency.

```bash
./xtf status alice data.log
```

---

### `profit`
Same as `status`, but applies profit to positive balances.

```bash
./xtf profit alice data.log
```

---

## 💹 Profit Calculation

- Controlled by environment variable:

```bash
export XTF_PROFIT=20
```

- If not set → default is **20% (0.2000)**
- Applied only to **positive balances**

---

## 📥 Input Format

Each log line must follow:

```plaintext
USER;DATETIME;CURRENCY;AMOUNT
```

### Example:

```plaintext
alice;2023-01-01 10:00:00;USD;100.0000
alice;2023-01-02 12:00:00;EUR;-50.0000
```

---

## 📏 Validation Rules

- USER must be non-empty  
- DATETIME must match exact format  
- CURRENCY must be 3 uppercase letters  
- AMOUNT must be decimal with 4 digits after `.`  

---

## 📊 Output Examples

### list

```plaintext
alice;2023-01-01 10:00:00;USD;100.0000
```

---

### list-currency

```plaintext
EUR
USD
```

---

### status

```plaintext
EUR : -50.0000
USD : 100.0000
```

---

### profit (XTF_PROFIT=20)

```plaintext
USD : 120.0000
```

---

## ⚠️ Error Handling

Script checks:

- invalid arguments  
- missing user  
- missing files  
- incorrect file format  
- invalid datetime or currency  

Errors are printed to **stderr** and script exits with code `1`.

---

## 🧠 Implementation Details

- Uses `awk` for:
  - filtering
  - aggregation
  - calculations
- Uses `sed` for trimming input
- Uses `gzip -d -c` for reading compressed logs
- Uses environment variables for configuration

---

## 📌 Notes

- Script is POSIX-compliant (`POSIXLY_CORRECT=yes`)
- Numeric output uses `LC_NUMERIC=en_US.UTF-8`
- Multiple currencies can be passed using repeated `-c` flags

---
