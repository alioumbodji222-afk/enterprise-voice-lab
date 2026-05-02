# 🔧 Troubleshooting Guide — CUCM ↔ CUBE ↔ Teams & Twilio

## Quick Diagnostic Commands

```ios
! Overall status
show cube status
show dial-peer voice summary
show sip-ua status
show sip-ua connections tcp tls detail

! Active calls
show call active voice brief
show call active voice compact

! SIP debugging
debug ccsip messages
debug voip ccapi inout

! Translation testing
test voice translation-rule 1 8812176411002
test voice translation-rule 2 +12176411002
test voice translation-rule 3 90613327647

! Stop all debugs
undebug all
```

## Common Issues & Solutions

### 1. Trunk "No Service" or "Unknown"

**Symptoms:** CUCM shows trunk as "No Service" or "Unknown - OPTIONS Ping not enabled"

**Diagnostic:**
```ios
show sip-ua connections tcp detail
! Look for connections from CUCM IP
```

**Common causes:**
- OPTIONS Ping not enabled in SIP Profile → Enable it
- Wrong transport (TLS vs TCP mismatch) → Verify Security Profile
- CUBE not listening on correct port → Check `show sip-ua status`
- DNS resolution issue → Use direct IP instead of FQDN

### 2. 404 Not Found — No matching outgoing dial-peer

**Symptoms:** CUBE returns 404 to CUCM

**Diagnostic:**
```ios
! Check what number arrives at CUBE
debug ccsip messages
! Look for: INVITE sip:XXXXX@...

! Then verify pattern maps
show voice class e164-pattern-map 200
show voice class e164-pattern-map 300
```

**Common causes:**
- e164-pattern-map wrong number of dots → Count carefully!
- Translation rule not applied → Check translation-profile assignment
- Dial-peer missing `destination e164-pattern-map` → Add it

### 3. 488 Not Acceptable Here — CannotSupportAnyMedia

**Symptoms:** Teams rejects with 488, SDP shows `m=audio 0`

**Diagnostic:**
Look at the INVITE sent to Teams:
```
m=audio 0 RTP/SAVP ...
         ^
         Port 0 = no media offered
```

**Common causes:**
- CUCM sends Opus/G.729 without G.711 → Fix Region codec preference
- Early Offer with incompatible codecs → Disable Early Offer or use MTP
- CUBE can't transcode Opus → Ensure G.711 is in codec list

### 4. BYE cause=86 — Call drops immediately after answer

**Symptoms:** Call connects, rings, Teams answers, then drops in < 1 second

**Diagnostic:**
```
CUBE → CUCM: 200 OK with m=audio RTP/SAVP (sRTP)
CUCM → CUBE: ACK (Content-Length: 0, no SDP)
CUBE → CUCM: BYE Reason: Q.850;cause=86
```

**Cause:** CUBE sends sRTP to non-secure CUCM → CUCM can't negotiate

**Fix:**
```ios
dial-peer voice 1 voip
 no srtp
dial-peer voice 4 voip
 no srtp
voice service voip
 sip
  srtp fallback
```

### 5. Call drops after 15 seconds (Teams → CUCM)

**Symptoms:** Inbound Teams call connects, audio works briefly, then drops

**Diagnostic:**
Check the 200 OK sent back to Teams:
```
c=IN IP4 192.168.x.x    ← Private IP! Teams can't reach this
```

**Cause:** SIP Profile 200 not applied on inbound Teams dial-peer

**Fix:**
```ios
dial-peer voice 3 voip
 voice-class sip tenant 200
```

### 6. One-way or no audio

**Symptoms:** Call connects but no audio or audio only in one direction

**Diagnostic:**
```ios
show call active voice brief
! Check TX/RX packet counts
! TX:0 RX:77 = CUBE receives but doesn't send
```

**Common causes:**
- NAT not configured for RTP ports → Add UDP 16384-16386 port forwarding
- SIP ALG on router modifying SDP → Disable SIP ALG
- Bind interface wrong (Gi1 vs Gi2) → Verify bind on each dial-peer
- SDP IP not rewritten → Verify sip-profiles rules

### 7. Twilio timeout — No response

**Symptoms:** CUBE sends INVITE to Twilio, no response, 408 timeout

**Diagnostic:**
```ios
ping <twilio-trunk>.pstn.twilio.com source GigabitEthernet2
```

**Common causes:**
- Wrong Twilio region endpoint → Use localized URI (ashburn/dublin)
- IP not in Twilio ACL → Add public IP in Twilio Termination settings
- Trial account limitations → Verify Caller ID must be verified
- SIP ALG blocking UDP 5060 → Disable or use TCP transport

## SIP Response Code Reference

| Code | Meaning | Typical Cause |
|------|---------|---------------|
| 100 | Trying | Normal - request received |
| 180 | Ringing | Normal - remote party alerting |
| 183 | Session Progress | Early media (ringback tone) |
| 200 | OK | Call answered / request successful |
| 404 | Not Found | No matching dial-peer |
| 408 | Request Timeout | Remote party not responding |
| 480 | Temporarily Unavailable | User offline or DND |
| 486 | Busy Here | User on another call |
| 488 | Not Acceptable | Codec/media negotiation failed |
| 503 | Service Unavailable | Server overloaded or down |

## Q.850 Cause Codes

| Code | Meaning | Action |
|------|---------|--------|
| 1 | Unallocated number | Check dial-peer routing |
| 17 | User busy | Normal |
| 47 | Resource unavailable | Check media/codec |
| 79 | Service not implemented | Codec incompatibility |
| 86 | Channel unacceptable | sRTP/RTP mismatch |
| 96 | Normal call clearing | Normal hangup |
| 102 | Recovery on timer expiry | Timeout |
