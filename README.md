# 🔍 Port Sniffer CLI (Rust)

A fast, minimal **command-line TCP port scanner** written in **Rust**.  
It scans all 65,535 ports on a target IP using **multi-threading** to detect open ports efficiently.

No external crates. No fluff. Just threads, sockets, and honesty.

---

## 📸 Example Output

Below is a real terminal run showing detected open ports:

![Terminal Output](./assets/Screenshot%202026-01-15%20161527.png)

---

## ⚙️ What This Tool Does

- Scans TCP ports from **1 to 65535**
- Uses **multiple threads** to speed up scanning
- Supports **IPv4 and IPv6**
- Prints only **open ports**
- Uses Rust’s standard library (`TcpStream`, threads, channels)

Closed ports? Ignored.  
Open ports? Publicly exposed. (As they should be.)

---

## 🛠️ Requirements

- Rust installed  
  Check with:
  ```bash
  rustc --version


## How to Run 
- clone this repo 
    ```bash 
    cargo run -- -j <IP_ADDRESS>
    default threads 4 
```bash
 cargo run -- -j <Number of threads> <IP_ADDRESS>
