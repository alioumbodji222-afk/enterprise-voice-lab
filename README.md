# 🌐 Enterprise Voice Lab — CUCM ↔ CUBE ↔ Microsoft Teams & Twilio

> **Multi-SBC Enterprise Voice Integration Lab** — Cisco CUCM 14.0, CUBE (CSR1000V), Microsoft Teams Direct Routing & Twilio Elastic SIP Trunking

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-IOS%20XE%2016.12-green.svg)]()
[![Teams DR](https://img.shields.io/badge/Teams-Direct%20Routing-7B83EB.svg)]()
[![Twilio](https://img.shields.io/badge/Twilio-Elastic%20SIP-F22F46.svg)]()

---

## 📋 Project Overview

This lab demonstrates a **production-grade enterprise voice architecture** integrating:

- **Cisco Unified Communications Manager (CUCM) 14.0** — On-premise PBX
- **Cisco CUBE (CSR1000V / IOS XE 16.12.5)** — Session Border Controller
- **Microsoft Teams Direct Routing** — Cloud UC platform
- **Twilio Elastic SIP Trunking** — Cloud PSTN provider

The CUBE acts as a **B2BUA (Back-to-Back User Agent)** at the network border, handling protocol translation, NAT traversal, codec negotiation, and RTP↔sRTP media conversion between all platforms.

### 🎯 What This Lab Demonstrates

- SIP trunk configuration between CUCM and CUBE (TCP 5060)
- TLS 5061 connectivity with Microsoft Teams PSTN Hub
- sRTP ↔ RTP media conversion (Teams requires sRTP, CUCM uses RTP)
- NAT traversal with SIP profile header manipulation
- E.164 number translation with regex-based translation rules
- Twilio Elastic SIP Trunking integration for PSTN breakout
- Dial-peer routing logic with preference-based failover
- Certificate management (ZeroSSL + DigiCert Root CA)

---

## 🏗️ Architecture

```
                    TCP 5060 (RTP)                    TLS 5061 (sRTP)
┌──────────┐    ◄───────────────────►    ┌──────────┐    ◄──────────────────►    ┌──────────────┐
│          │                             │          │                             │              │
│  CUCM    │         LAN Network         │   CUBE   │         WAN / Internet      │  Microsoft   │
│  14.0    │◄──────────────────────────► │ CSR1000V │◄──────────────────────────►│    Teams      │
│          │    192.168.59.0/24          │          │    NAT: Public IP           │              │
│  Jabber  │                             │  B2BUA   │                             │ Direct Route │
│  CSF     │                             │  SBC     │                             │              │
└──────────┘                             │          │                             └──────────────┘
                                         │          │
                                         │          │         UDP 5060 (RTP)
                                         │          │◄──────────────────────────►┌──────────────┐
                                         │          │                            │              │
                                         └──────────┘                            │   Twilio     │
                                          Gi1    Gi2                             │ Elastic SIP  │
                                         (LAN)  (WAN)                            │   Trunk      │
                                                                                 │              │
                                                                                 └──────────────┘
                                                                                       │
                                                                                       ▼
                                                                                 ┌──────────────┐
                                                                                 │    PSTN      │
                                                                                 │  (Worldwide) │
                                                                                 └──────────────┘
```

### Network Topology

| Component | LAN Interface | WAN Interface | Role |
|-----------|--------------|---------------|------|
| **CUCM** | `192.168.59.x` | — | Call Processing, User Management |
| **CUBE Gi1** | `192.168.59.x` | — | SIP signaling + RTP toward CUCM |
| **CUBE Gi2** | — | `192.168.1.x` | SIP/TLS + sRTP toward Teams & Twilio |
| **Box/Router** | — | NAT: `Public IP` | NAT, Port Forwarding |
| **Teams** | — | `sip.pstnhub.microsoft.com` | Cloud UC |
| **Twilio** | — | `*.pstn.twilio.com` | Cloud PSTN |

---

## 📞 Call Flows

### Outbound: CUCM → CUBE → Teams

```
Jabber dials 81002
  → CUCM Route Pattern 8XXXX (Teams_PT)
    → Transform Mask: 881217641XXXX → 8812176411002
      → SIP Trunk → CUBE (TCP 5060)
        → Dial-peer 1 INBOUND (uri via CUCM)
          → Translation Rule: 8812176411002 → +12176411002
            → Dial-peer 2 OUTBOUND (e164-pattern-map 200)
              → SIP Profile 200 (NAT rewrite + sRTP)
                → TLS 5061 → sip.pstnhub.microsoft.com
                  → Teams user rings 📞
```

### Inbound: Teams → CUBE → CUCM

```
Teams user dials 11000
  → Teams Dial Plan normalizes → +12176411000
    → INVITE → sbc.example.com:5061 (TLS)
      → CUBE Dial-peer 3 INBOUND (uri to 290)
        → SIP Profile 290 (ICE cleanup)
          → Translation Rule: +12176411000 → 11000
            → Dial-peer 4 OUTBOUND (server-group → CUCM)
              → CUCM receives call for DN 11000
                → Jabber rings 📞
```

### Outbound: CUCM → CUBE → Twilio (PSTN)

```
Jabber dials 90613XXXXXXX
  → CUCM Route Pattern 90XXXXXXXXX (PSTN_PT)
    → SIP Trunk → CUBE (TCP 5060)
      → Dial-peer 1 INBOUND
        → Translation Rule: 90613XXXXXXX → +33613XXXXXXX
          → Dial-peer 6 OUTBOUND (e164-pattern-map 300)
            → session target: *.pstn.twilio.com (UDP 5060)
              → Twilio → PSTN → Mobile rings 📞
```

---

## 🔧 Key Components

### Dial-Peers

| Tag | Direction | Description | Transport | Bind | sRTP |
|-----|-----------|-------------|-----------|------|------|
| 1 | Inbound | From CUCM | TCP 5060 | Gi1 | No |
| 2 | Outbound | To Teams (Primary) | TLS 5061 | Gi2 | Yes |
| 21 | Outbound | To Teams (Secondary) | TLS 5061 | Gi2 | Yes |
| 22 | Outbound | To Teams (Tertiary) | TLS 5061 | Gi2 | Yes |
| 3 | Inbound | From Teams | TLS 5061 | Gi2 | Yes |
| 4 | Outbound | To CUCM | TCP 5060 | Gi1 | No |
| 5 | Inbound | From Twilio | UDP 5060 | Gi2 | No |
| 6 | Outbound | To Twilio | UDP 5060 | Gi2 | No |

### SIP Profiles

| Profile | Role | Key Rules |
|---------|------|-----------|
| **200** | Outbound to Teams | NAT SDP rewrite (private → public IP), Contact FQDN, sRTP lifetime `\|2^31` |
| **290** | Inbound from Teams | ICE attribute removal, X-MS-SBC header injection |
| **299** | Global (OPTIONS) | NAT in OPTIONS responses to Teams health checks |

### Translation Rules

| Rule | Direction | Pattern | Result | Example |
|------|-----------|---------|--------|---------|
| 1 | CUCM → Teams | `^88(1217641....)` | `+\1` | 8812176411002 → +12176411002 |
| 2 | Teams → CUCM | `^\+1217641(....)` | `\1` | +12176411002 → 1002 |
| 3 | CUCM → Twilio | `^90(.........)` | `+33\1` | 90613327647 → +33613327647 |

### Voice Class Tenant 200 (Teams)

```
voice class tenant 200
 registrar dns:sip.pstnhub.microsoft.com scheme sips
 localhost dns:sbc.example.com
 srtp-crypto 1 AES_CM_128_HMAC_SHA1_80
 session transport tcp tls
 bind control source-interface GigabitEthernet2
 bind media source-interface GigabitEthernet2
 sip-profiles 200
 sip-profiles 290 inbound
```

---

## 🔐 Security

### TLS & Certificates

| Component | Details |
|-----------|---------|
| Identity Certificate | ZeroSSL (DV) for SBC FQDN |
| Root CA | DigiCert Global Root G2 |
| TLS Version | 1.2 (mandatory for Teams) |
| Cipher Suite | ECDHE-RSA-AES256-GCM-SHA384 |

### Media Security

```
CUCM ←── RTP (clear) ──→ CUBE ←── sRTP (encrypted) ──→ Teams
                          │
                    srtp fallback
                    (automatic conversion)
```

### NAT Traversal

SIP Profile 200 rewrites all private IPs in SDP/SIP headers to the public NAT IP:
- `c=IN IP4 private_ip` → `c=IN IP4 public_ip`
- `Contact: @private_ip` → `Contact: @sbc.example.com`
- `a=rtcp:... private_ip` → `a=rtcp:... public_ip`
- `a=candidate:... private_ip` → `a=candidate:... public_ip`

---

## 📊 Problems Solved

| # | Problem | Root Cause | Solution |
|---|---------|-----------|----------|
| 1 | Jabber can't connect | DNS suffix missing for short hostname | Added DNS search suffix |
| 2 | Trunk "No Service" | FQDN resolving to wrong IP (WAN vs LAN) | Changed to direct IP |
| 3 | Dial-peers DOWN | Wrong session targets, same preferences | Fixed targets + preferences 1/2/3 |
| 4 | 488 Not Acceptable (Early Offer) | CUCM sends Opus+G.729 without G.711 | Fixed Region codec + disabled Early Offer |
| 5 | BYE cause=86 (Delayed Offer) | CUCM ACK without SDP answer | srtp fallback + Region Default↔MSTEAMS |
| 6 | Call drops after 15s (Teams→CUCM) | Private IP in 200 OK to Teams | Added tenant 200 on dial-peer 3 |
| 7 | OPTIONS with private IP | SIP Profile 299 not applied globally | Applied 299 in voice service voip |

---

## 📁 Repository Structure

```
├── README.md                          # This file
├── LICENSE                            # MIT License
├── index.html                         # Interactive portfolio (GitHub Pages)
├── docs/
│   ├── LLD_Architecture.md            # Low-Level Design document
│   ├── Call_Flows.md                   # Detailed call flow analysis
│   ├── SIP_Profiles_Explained.md      # SIP Profile rules breakdown
│   └── Troubleshooting_Guide.md       # Common issues & solutions
├── configs/
│   ├── cube-sanitized.conf            # CUBE running config (sanitized)
│   ├── dial-peers.conf                # Dial-peer configurations
│   ├── sip-profiles.conf              # SIP Profile rules
│   ├── translation-rules.conf         # Number translation rules
│   └── tenant-200.conf                # Teams tenant configuration
└── diagrams/
    ├── topology.svg                   # Network topology diagram
    └── call-flow.svg                  # SIP call flow diagram
```

---

## 🛠️ Lab Environment

| Component | Version | Platform |
|-----------|---------|----------|
| CUCM | 14.0.1 | VMware (VM) |
| CUBE | IOS XE 16.12.5 | CSR1000V on GNS3 |
| Jabber | 15.x | Windows CSF Device |
| Teams | Cloud | Microsoft 365 |
| Twilio | Elastic SIP | Cloud |
| DNS | Windows Server | VMware (VM) |
| NAT/FW | Box Router | Hardware |

---

## 📜 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Aliou M.** — IP Telephony / VoIP Engineer

- 8+ years experience in UCaaS/CCaaS platforms
- Cisco CUCM, CUBE, Avaya Aura, Microsoft Teams, Amazon Connect
- Specializing in SBC deployment, SIP trunking, and UC migrations
- GitHub: [alioumbodji222-afk](https://github.com/alioumbodji222-afk)
- Portfolio: [Live Demo](https://alioumbodji222-afk.github.io/enterprise-voice-lab/)

---

## ⚠️ Disclaimer

This is a **lab environment** for educational and demonstration purposes. All IP addresses, FQDNs, and credentials shown in configurations have been **sanitized**. Do not use these configurations in production without proper security review and adaptation to your environment.
