## 🧠 Protocol Overview (S7comm-Plus / OMS)
This tool uses the **S7comm-Plus** protocol (often called OMS), which is the standard for modern Siemens automation (S7-1200 and S7-1500).

- **Symbolic Access:** Unlike older protocols that required raw memory addresses (like `DB1.DBW4`), S7comm-Plus allows us to use **Symbolic Names**. We can access "Optimized" data blocks by their actual names (e.g., `Data.Motor_Speed`).
- **High Security:** It uses **TLS (Transport Layer Security)** to encrypt all communication. This prevents unauthorized users from "sniffing" or tampering with PLC data.
- **Efficiency:** It is designed to handle high-speed data exchange with minimal overhead on the PLC CPU.

---

## 🚀 Installation & Setup
If you are receiving this folder for the first time, follow these steps to set up the terminal:

### 1. Build the Application
You must compile the source code into a binary file for your operating system. Open your terminal in the `src/DriverTest` folder and run:
```bash
# For Linux
dotnet publish -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true -o ./publish

# For Windows
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o ./publish
```

### 2. Make it a Global Command (Linux Only)
To use the `my-plc` command from any directory, move the compiled file to your system bin folder:
```bash
sudo mv ./publish/DriverTest /usr/local/bin/my-plc
sudo chmod +x /usr/local/bin/my-plc
```

---

## 🏗️ Usage Reference

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`scan`** | `scan` | Lists all PLC tags in "Industrial Order" (by DB and Memory Position). |
| **`search`** | `search BUFER` | Filters the list to show only tags containing your search term. |
| **`livescan`** | `livescan` | Monitors values in real-time without screen flickering. |
| **`read`** | `read 110` | Reads a single ID or a range if you specify a length. |
| **`write`** | `write 110` | Write one value to an ID or a batch to multiple IDs. |
| **`ping`** | `ping` | Checks the network response time from the PLC. |
| **`clear`** | `clear` | Cleans the terminal screen. |
| **`info`** | `info` | Shows connection details and variable counts. |
| **`exit`** | `exit` | Closes the terminal safely. |

---

## 💎 Advanced Features

### 🏗️ Industrial Sorting
Unlike standard alphabetical lists, this terminal groups variables by their **Data Block (DB)** and then sorts them by their **Physical Offset**. This means if you see IDs `110, 111, 112` in the list, they are perfectly consecutive in the PLC memory.

### 🎯 Precision ID Writing
You can target multiple specific addresses at once without hitting the variables in between.
- **Example:** `write 110, 115, 120` followed by `10, 20, 30` will only update those three specific words.

### ⚡ Smart Batching
If you need to fill an entire array:
- Enter a **single ID** (e.g., `100`).
- Enter **multiple values** separated by commas (e.g., `1, 2, 3, 4, 5`).
- The program will automatically fill `100, 101, 102, 103, 104`.

---

## ⚠️ Requirements
- **PLC Firmware:** S7-1500 (V2.9+) or S7-1200 (V4.5+) with "Secure Communication" enabled in TIA Portal.
- **OpenSSL:** Requires `libcrypto-3` and `libssl-3`. These are included in the source but must be available to the runtime.
- **.NET Runtime:** Works on .NET 8.0 environments.

---

## 📁 Folder Structure
- **`src/`**: Contains the C# source code for the terminal and the core driver.
- **`plc/`**: Optional folder for PLC project backups or configurations.
- **`README.md`**: This manual.

*Developed for high-precision PLC commissioning and debugging.*
