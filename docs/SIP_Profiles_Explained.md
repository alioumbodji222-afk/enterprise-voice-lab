# 🔧 SIP Profiles Explained — How CUBE Manipulates SIP/SDP

## Overview

SIP Profiles are regex-based rules that modify SIP headers and SDP body content as messages pass through the CUBE. They are essential for NAT traversal, protocol interoperability, and security compliance.

## Profile 200 — Outbound to Teams (NAT + sRTP)

**Applied via:** `voice class tenant 200 → sip-profiles 200`
**Scope:** All outbound requests and responses toward Teams

### Rules Breakdown

| Rule | Direction | Target | What it does | Why |
|------|-----------|--------|-------------|-----|
| 10 | Request | Contact header | Replace `@private_ip:` with `@sbc.example.com:` | Teams requires the SBC FQDN in Contact |
| 20 | Response | Contact header | Same as rule 10 for responses | Consistent FQDN in all messages |
| 30 | Request | Request-URI | Add `;user=phone` parameter | Teams SIP compliance |
| 40 | Request | User-Agent | Append `X-MS-SBC: Cisco UBE/CSR1000V` | Identify as Microsoft-certified SBC |
| 71-74 | Both | SDP c= | Replace private IP with public NAT IP | Teams must reach the SBC via public IP for media |
| 80 | Request | SDP a=crypto | Append `\|2^31` to crypto line | sRTP lifetime — Teams requirement |
| 90 | Response | SDP a=crypto | Same as 80 for responses | Consistent sRTP lifetime |
| 300-310 | Both | SDP a=rtcp | Replace private IP in RTCP address | NAT for RTCP feedback channel |
| 320-350 | Both | SDP a=candidate | Replace private IP in ICE candidates | NAT for ICE connectivity checks |

### Example: Before and After Profile 200

```
BEFORE (raw CUBE output):
  Contact: <sip:11000@192.168.1.130:5061>
  c=IN IP4 192.168.1.130
  a=crypto:1 AES_CM_128_HMAC_SHA1_80 inline:base64key
  a=rtcp:16385 IN IP4 192.168.1.130

AFTER (profile 200 applied):
  Contact: <sip:11000@sbc.example.com:5061>
  c=IN IP4 203.0.113.50
  a=crypto:1 AES_CM_128_HMAC_SHA1_80 inline:base64key|2^31
  a=rtcp:16385 IN IP4 203.0.113.50
```

## Profile 290 — Inbound from Teams (Cleanup)

**Applied via:** `voice class tenant 200 → sip-profiles 290 inbound`
**Scope:** Inbound requests from Teams only

### Rules Breakdown

| Rule | Direction | Target | What it does | Why |
|------|-----------|--------|-------------|-----|
| 40 | Response | Server header | Append `X-MS-SBC` identification | Microsoft SBC certification compliance |
| 50 | Request | SDP a=ice-* | Replace with `a=label:main-audio` | CUBE doesn't support ICE — remove all ICE attributes |
| 60 | Request | SDP attributes | Same for generic attributes | Catch any remaining ICE lines |

### Why Remove ICE?

Teams uses ICE (Interactive Connectivity Establishment) for NAT traversal on the client side. The CUBE doesn't support ICE and would choke on these attributes. Profile 290 strips them and replaces with a harmless `a=label:main-audio`.

## Profile 299 — Global OPTIONS (NAT)

**Applied via:** `voice service voip → sip → sip-profiles 299`
**Scope:** Global — all SIP messages not handled by other profiles

### Rules Breakdown

| Rule | Direction | Target | What it does | Why |
|------|-----------|--------|-------------|-----|
| 9 | Request | Via header | Replace private IP with public IP | OPTIONS Via should show public IP |
| 40 | Response | SDP c= | Replace private IP with public IP | OPTIONS SDP should show public IP |
| 50 | Response | SDP audio c= | Replace private IP with public IP | Audio-specific connection info |

### Why a Separate Profile for OPTIONS?

OPTIONS messages are handled at the SIP UA level, not through dial-peers. The tenant 200 / profile 200 only applies to calls matched by dial-peers. Global profile 299 catches OPTIONS that don't go through the dial-peer matching process.

## Where Each Profile is Applied

```
voice class tenant 200
 sip-profiles 200              ← outbound (requests + responses going TO Teams)
 sip-profiles 290 inbound      ← inbound (requests coming FROM Teams)

voice service voip
 sip
  sip-profiles 299             ← global (OPTIONS and unmatched messages)

Dial-peer → Profile mapping:
 DP 1  (CUCM in)    → no profile (RTP direct, no manipulation needed)
 DP 2  (Teams out)   → tenant 200 → profiles 200 + 290
 DP 21 (Teams out)   → tenant 200 → profiles 200 + 290
 DP 22 (Teams out)   → tenant 200 → profiles 200 + 290
 DP 3  (Teams in)    → tenant 200 → profiles 200 + 290
 DP 4  (CUCM out)    → no profile (RTP direct)
 DP 5  (Twilio in)   → no profile (standard SIP)
 DP 6  (Twilio out)  → no profile (standard SIP)
```
