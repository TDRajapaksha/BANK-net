# 🏦 TD Bank Enterprise Network System - Cisco Packet Tracer


## 📖 Project Overview
This project simulates a comprehensive enterprise network infrastructure for a banking organization. It demonstrates advanced real-world networking concepts including network segmentation, DHCP pooling, DNS resolution, Email services (SMTP/POP3), Wireless LAN Controller (WLC) deployments, IoT integration, and Access Control Lists (ACLs).

## 📸 Network Topology Diagram
*(Upload your `topology.png` to your repository to display it here)*
![Network Topology Diagram](assets/topology.png)

---

## 🚀 Key Features
- **Segmented Departmental Networks**: Isolates key business units (Finance, HR, Office, Customer, Secure Room).
- **Centralized Services**: DHCP, DNS/Web, and Email hosted on a single server farm.
- **Wireless Networking**: Lightweight Access Points (LAPs) managed by a WLC.
- **IoT Security Integration**: Physical security via Webcam and Motion Detector.
- **Network Hardening**: ACLs configured to restrict inter-VLAN traffic.

---

## 🛠️ Technologies & Protocols Implemented
| Technology | Description |
| :--- | :--- |
| **VLANs & Subnetting** | Segregated broadcast domains. |
| **DHCP (Server Pool)** | 5 distinct pools configured for different departments. |
| **DNS & Web Service** | Local DNS resolution for `www.td_bank.com`. |
| **Email Service** | Internal mail server using SMTP (Port 25) and POP3 (Port 110). |
| **Wireless (WLAN)** | WLC, Lightweight APs, WPA2-PSK security. |
| **IoT** | Home Gateway connecting surveillance devices. |
| **ACL (Access Control)** | Filtering traffic between departments. |

---

## 📍 IP Addressing & Subnet Scheme

**DHCP Server Pools configured for each department:**

| Department | Default Gateway | DNS Server | DHCP Start Pool | Subnet Mask | Max Users |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Office & Admin** | `192.168.10.1` | `10.10.10.10` | `192.168.10.10` | `255.255.255.0` | 50 |
| **Finance** | `192.168.20.1` | `10.10.10.10` | `192.168.20.10` | `255.255.255.0` | 100 |
| **HRM (Human Resources)** | `192.168.30.1` | `10.10.10.10` | `192.168.30.10` | `255.255.255.0` | 100 |
| **Customer Zone** | `192.168.40.1` | `10.10.10.10` | `192.168.40.10` | `255.255.255.0` | 100 |
| **Secure Room/IoT** | `192.168.50.1` | `10.10.10.10` | `192.168.50.10` | `255.255.255.0` | 100 |

**Static Server IPs:**
*   **DHCP Server / Email Service:** `10.10.10.10`
*   **DNS Server / Web Server:** `10.10.10.10`

---

## 🌐 Services Breakdown

### 1. DHCP (Dynamic Host Configuration Protocol)
![DHCP Server Configuration](assets/dhcp_config.png)
Managed via the central server, it serves IP addresses, default gateways, and the DNS server IP (`10.10.10.10`) to all nodes across the 5 subnets.

### 2. DNS & Web Hosting
![DNS / Web Server Configuration](assets/dns_config.png)
The `DNS / WEB Server` hosts a local DNS `A Record`.
*   **Domain:** `www.td_bank.com`
*   **Resolves to:** `10.10.10.10`
*   **Function:** End-user devices can access the internal bank web portal using a user-friendly URL instead of raw IP addresses.

### 3. Email Service
![Email Service Configuration](assets/email_config.png)
A dedicated Email server (SMTP/POP3) is configured for internal staff communication.
*   **Domain:** `td_bank.com` 
*   **Pre-configured Users:** `admin`, `finance`, `office`, `customer`, `secure`.
*   **Protocols:** POP3 and SMTP services are active for seamless internal mailing.

### 4. Wireless LAN (WLAN)
![Wireless Connection Interface](assets/wireless_connect.png)
Enterprise-grade Wi-Fi is provided using a Lightweight Access Point architecture.
*   **Controller:** Wireless LAN Controller (`192.168.40.20`).
*   **Access Points:** Lightweight Access Points centrally managed by the WLC.
*   **Security:** WPA2-PSK secured networks. SSIDs include `STAFF_WIFI` and `CUS_WIFI`.

### 5. Internet of Things (IoT)
![IoT Monitor Dashboard](assets/iot_monitor.png)
Simulated physical security infrastructure is deployed in the Secure Room.
*   **Devices:** `Motion Detector` and `Webcam`.
*   **Integration:** Connected to the network via a Home Gateway.
*   **Management:** Can be monitored and managed via the IoT Monitor application on the administrative laptop.

### 6. ACL (Access Control Lists)
ACLs are configured on the routers and multilayer switches to enforce strict security policies. For example, network traffic from the "Customer" zone is blocked from accessing the "Finance" or "HRM" confidential network zones.

---

## 📂 Setup & How to Use
1. **Prerequisites:** Install **Cisco Packet Tracer** (v8.0.0 or higher).
2. **Clone the Repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/TD-Bank-Network-System.git
