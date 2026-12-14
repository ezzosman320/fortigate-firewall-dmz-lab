# FortiGate Firewall & DMZ Security Lab

**How a firewall separates a trusted LAN, an untrusted internet, and a DMZ, and how a public web server is published without exposing the inside network.**

I built an enterprise-style perimeter security lab in EVE-NG with a **FortiGate-VM (FortiOS 7.6.8)**. Everything was configured through the FortiGate GUI: interfaces, routing, firewall policies, NAT, a DMZ web server published through a Virtual IP, and the security profiles.

> A lab environment, built for learning. FortiGuard security services need a subscription, so the security profiles ran under the limits of the evaluation license.

![Topology](images/topology.png)

## At a glance

| | |
|---|---|
| **Firewall** | FortiGate-VM, FortiOS 7.6.8, in EVE-NG |
| **Zones** | Three separate networks: LAN, DMZ and WAN |
| **Routing** | Default static route toward the WAN |
| **Policies** | LAN to WAN and DMZ to WAN, both with source NAT |
| **DMZ service** | Linux Mint web server running Nginx |
| **Publishing** | Virtual IP: WAN address `223.0.113.2` port 8080 forwarded to the DMZ server `192.168.20.10` port 80 |
| **Security profiles** | IPS, Antivirus, Web Filter and Application Control enabled |
| **Outside user** | A remote PC behind a branch router, reaching the firewall across a simulated internet |
| **Test result** | The published page answered `HTTP 200 OK` from the outside, and the VIP hit count went up to 3 |

## The lab network

- **FortiGate:** port1 faces the LAN, port2 faces the DMZ, and port3 faces the WAN.
- **Simulated internet:** an **ISP router** (connected to the FortiGate WAN port) and a **branch router (BR)** behind it. A remote PC at `192.168.30.10` sits behind the branch router and acts as a user on the internet.
- **Net:** a cloud on the branch router, attached to a host-only network card, so I can also test the DMZ from my own computer.

## The problem this solves

A company wants its employees to reach the internet, and wants customers to reach a public web server. But it must not let the internet reach the internal network, and a hacked web server must not become a door into the LAN. The answer is a firewall with three zones, each with its own rules.

| Zone | Trust level | Interface | What it holds |
|---|---|---|---|
| **LAN** | Trusted | port1, 192.168.68.132 | Internal users (192.168.68.0/24) |
| **DMZ** | Semi-trusted | port2, 192.168.20.1 | The public web server, 192.168.20.10 |
| **WAN** | Untrusted | port3, 223.0.113.2 | The internet, simulated by an ISP router and a branch router |

## How it is built

### 1. Interfaces and routing
- Separate interfaces and subnets for LAN, DMZ and WAN, with management access set per interface.
- A **default static route** toward the ISP router, `223.0.113.1`, and a test that LAN hosts reach the internet.

### 2. Firewall policies and NAT
Two outbound policies, each with **source NAT**, so private addresses leave the network using the firewall's WAN address:

| Policy | Direction | NAT |
|---|---|---|
| LAN to WAN | Internal users reach the internet | Source NAT |
| DMZ to WAN | The DMZ server reaches the internet (updates and packages) | Source NAT |

The FortiGate denies everything that no policy allows, so the DMZ cannot reach the LAN, and the WAN cannot reach anything that has not been published.

### 3. The DMZ web server
A Linux Mint server in the DMZ runs **Nginx** and serves a web page. It sits on its own network, away from the LAN.

### 4. Publishing the server: VIP and port forwarding
A **Virtual IP (VIP)** named `VIP_WebServer` publishes the server through the WAN interface:

| Field | Value |
|---|---|
| Interface | WAN (port3) |
| External address and port | `223.0.113.2`, TCP 8080 |
| Mapped to | `192.168.20.10`, TCP 80 |

An outside user connects to the firewall's address on port 8080, and the FortiGate forwards the traffic to the web server's port 80. This hides the server's real address, and it also hides the real port. A VIP only works together with a firewall policy that allows the traffic, so a policy references it.

### 5. Security profiles
I enabled the four main FortiGate security profiles:

| Profile | What it does |
|---|---|
| **IPS** | Detects and blocks known attack patterns |
| **Antivirus** | Scans traffic for malware |
| **Web Filter** | Controls access to websites by category |
| **Application Control** | Identifies and controls applications |

These features depend on FortiGuard subscription services, and an evaluation license limits some of them, such as live signature updates. I used the lab to learn where each profile is configured and how it is applied to a policy.

## Verification

### The firewall is up
![FortiGate dashboard](images/dashboard.png)

### Interfaces and routing
![Interfaces](images/interfaces.png)

![Default static route](images/static-route.png)

### Policies
![Firewall policies](images/policies.png)

### LAN internet access
A LAN host reaches the internet through the firewall:

![LAN internet test](images/lan-internet-test.png)

### The DMZ web server
Nginx running on the Linux Mint server, and the web page it serves:

![Nginx status](images/nginx-status.png)

![DMZ web page](images/dmz-web-page.png)

### Publishing with the VIP
The Virtual IP:

![Virtual IP](images/vip.png)

A user outside the network, behind the branch router, opens the published service on port 8080 with `curl`. The firewall forwards the request to the DMZ web server, and the server answers:

![External access test](images/external-access-test.png)

```
$ curl -v http://223.0.113.2:8080
*   Trying 223.0.113.2:8080...
* Connected to 223.0.113.2 (223.0.113.2) port 8080
> GET / HTTP/1.1
> Host: 223.0.113.2:8080
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Content-Type: text/html
...
<title>Enterprise DMZ</title>
<h1>FortiGate Enterprise Security Lab</h1>
<h2>DMZ Web Server</h2>
<p>Protected by FortiGate 7.6.8</p>
```

The request went to the firewall's WAN address on port 8080 and was answered by Nginx on port 80 in the DMZ. The real server address, `192.168.20.10`, was never exposed. After the test, the VIP hit count went up to **3**.

The forward traffic log shows the connection coming from the outside user to the VIP:

![Forward traffic log](images/forward-traffic-log.png)

### Security profiles
![Security profiles](images/security-profiles.png)

## Key concepts I learned

- **Zones and trust:** a DMZ is a separate network for public servers, so a compromised server does not reach the LAN.
- **Policy-based security:** the firewall allows only what a policy permits, and policy direction matters.
- **Source NAT:** it lets private addresses use the firewall's address to reach the internet.
- **VIP (destination NAT):** it publishes an internal server through the firewall, can change the port (8080 outside, 80 inside), and needs its own policy.
- **Licensing:** security profiles depend on FortiGuard services, which is important to plan for in a real deployment.

## Ideas to improve it

- Add HTTPS to the web server, and publish it on port 443.
- Restrict the VIP policy to the needed port, and add logging and alerts for it.
- Test the security profiles with a license that includes FortiGuard updates.
- Add a policy from the LAN to the DMZ, so administrators can manage the server.

## Author

Ezzaldien Osman, Junior Network Engineer
LinkedIn: [linkedin.com/in/ezzaldeen-osman-mohamed](https://linkedin.com/in/ezzaldeen-osman-mohamed)
