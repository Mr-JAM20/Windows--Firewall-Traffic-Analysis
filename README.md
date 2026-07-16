# Local Endpoint Firewall Behavior & Port Analysis Lab

## Objective
To observe, capture, and document how an enterprise-grade endpoint firewall dynamically impacts network traffic signatures, port discovery metrics, and host operating system responses.

## Lab Environment Layout
* **Attacker Machine:** Kali Linux v7.99 (VirtualBox Guest - Bridged Network Mode) | IP: `192.168.0.107`
* **Target Machine:** Windows Workstation Host | IP: `192.168.0.105`
* **Core Tooling:** Nmap, Windows Defender Firewall

---

## Phase 1: Attacking with Firewall Active (Default Hardened State)
In this phase, an aggressive port discovery sweep was launched from the Kali attacker node while Windows Defender Firewall was actively running on the target.

```bash
sudo nmap -Pn -F 192.168.0.105
```

### Observations & Analysis
* **Result:** `100 filtered tcp ports (no-response)`
* **Security Mechanics:** The network security filter intercepted all inbound `SYN` probes and silently dropped them. Because the packets were discarded without sending an acknowledgment or rejection message back to the sender, Nmap marks these targets as **Filtered**. This minimizes the target's network visibility and shields potential core vulnerabilities from attackers.

---

## Phase 2: Attacking with Firewall Disabled (Exposed Attack Surface)
To observe the baseline communication layer of the native operating system, the Windows Defender Firewall was temporarily disabled on the target machine, and the identical scan profile was executed.

```bash
sudo nmap -Pn -F 192.168.0.105
```

### Observations & Analysis
* **Result:** `97 closed tcp ports (reset)` and `3 open ports`
* **Security Mechanics:** Without an active firewall layer filtering traffic, incoming packets passed directly into the native Windows network stack. 
* **The Active Attack Surface:** Three core enterprise Windows network protocols were instantly exposed to the network:
  1. **Port 135/tcp (msrpc):** Microsoft Remote Procedure Call, used for system management.
  2. **Port 139/tcp (netbios-ssn):** NetBIOS Session Service.
  3. **Port 445/tcp (microsoft-ds):** Microsoft Directory Services, powering Server Message Block (SMB) file/printer sharing.
* **TCP Stack Behavior:** The remaining 97 ports shifted from a hidden state to a **Closed** state. Instead of silent discarding, the native Windows kernel actively generated an outbound **TCP RST (Reset)** flag back to the Kali machine, explicitly confirming that the host was active but no service was listening on that particular port.

---

## Key Takeaways
1. **Firewalls Prevent Passive Fingerprinting:** A host with an inactive firewall leaks critical operating system information immediately, shortening the reconnaissance window for an external threat actor.
2. **Dropping vs. Rejecting:** Firewalls favor a "drop" profile (Filtered) to intentionally exhaust scanner resources and timing queues, whereas a bare operating system utilizes "reject/reset" mechanics which allow scanning toolsets to map environments in under a second.
## contact me on my email
[Contact Me]ayesa.jam@gmail.com
[phone]0769964181
[phone]0104312267

