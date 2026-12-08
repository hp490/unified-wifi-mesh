# Figure 8. DPP Onboarding – MAP DPP Auth Exchange (Explicit Chirp)

Source: Wi-Fi EasyMesh Specification v6.0, §5.3.1, Figure 8 (p.32). © Wi-Fi Alliance. Personal study notes only.

Legend: dotted arrow = broadcast, solid arrow = unicast.

Participants: User, Mobile App, Enrollee, MAP Agent A1, MAP Agent A2, MAP Controller / DPP Configurator (A1, A2 and the Controller form the "MAP Network").

## Sequence diagram

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#dbeafe','primaryBorderColor':'#1d4ed8','primaryTextColor':'#111827','actorBkg':'#fde68a','actorBorder':'#b45309','actorTextColor':'#111827','noteBkgColor':'#fef9c3','noteBorderColor':'#ca8a04','signalColor':'#1e3a8a','signalTextColor':'#111827','sequenceNumberColor':'#ffffff','activationBkgColor':'#bfdbfe'}}}%%
sequenceDiagram
    autonumber
    actor U as User
    participant M as Mobile App
    participant E as Enrollee
    participant A1 as MAP Agent A1
    participant A2 as MAP Agent A2
    participant C as MAP Controller / DPP Configurator

    rect rgb(219,234,254)
    Note over C,A2: Step 0 (optional): Controller may pre-enable CCE
    C->>A1: DPP CCE Indication [enable CCE]
    C->>A2: DPP CCE Indication [enable CCE]

    U->>E: 1. Power on, enter DPP onboarding mode
    U->>M: 2. Launch onboarding app
    M->>M: 3. Scan bootstrap info {PubKey, mac, channelList X,Y, DPP V2}
    rect rgb(134,239,172)
    Note over M: Step 3 implementation note: DPP URI currently generated with C:81/12 and M: set to the mesh_backhaul_2g interface MAC.<br/>Required: use the mesh_sta_5g interface MAC for M: and C:115/44,124/149.
    end
    U->>M: 4. Send scanned info
    M->>C: 5. DPP URI (DPP Version 2)
    rect rgb(134,239,172)
    Note over C: Step 5 implementation note: A data element is used to bootstrap the enrollee DPP URI in the configurator.
    end
    Note over C: 6. If CCE not yet advertised, instruct agents to start
    C->>A1: 7. DPP CCE Indication [enable CCE]
    C->>A2: 7. DPP CCE Indication [enable CCE]
    rect rgb(134,239,172)
    Note over A1,A2: Step 7 implementation note:<br/>CCE is currently enabled<br/>on backhaul VAPs.<br/>Required by the specification:<br/>enable CCE on fronthaul VAPs instead.
    end
    A1-->>E: 8. Beacon with CCE
    A2-->>E: 9. Beacon with CCE
    rect rgb(134,239,172)
    Note over E,A2: Steps 8-9 status:<br/>CCE beacons are available on channel 36.<br/>Channel 36 is valid for DPP, and channel 44 is not mandatory.
    end
    end

    rect rgb(255,237,213)
    Note over E,C: Enrollee chirping procedure
    Note over E: 10. No DPP msg received, rescan, rebuild channelList (A1/A2 channels)
    rect rgb(134,239,172)
    Note over E: Step 10 implementation note:<br/>Channel list generation fails<br/>when mesh_backhaul_2g is used.<br/>The channel list is generated<br/>when mesh_sta_5g is used.
    end
    E-->>A1: 11. Chirp on A1 channel, H(chirp+PubKey)
    rect rgb(134,239,172)
    Note over E: Step 11 status: Fixed. Chirps are sent on channel 36 (5180 MHz) using VAP index 15 (mesh_sta_5g).
    end
    Note over A2: 12. Idle
    Note over A1: 13. Listens for chirp on its channel
    A1->>C: 14. Proxied Encap DPP [Presence Announcement]
    Note over E: 15. Listen 2 s
    Note over E: 16. No AuthRequest, move to next channel
    C-->>A1: 17. Response/ack
    C->>A1: 18. Proxied Encap DPP [AuthRequest + H(chirp+PubKey)] to ALL agents
    C->>A2: 18. (same, all agents)
    E-->>A2: 19. Chirp on A2 channel, H(chirp+PubKey)
    Note over A2: 20. Chirp received
    Note over E: 21. Listen 2 s
    A2->>E: 22. DPP AuthRequest (Hash(PubKey))
    Note over E,A2: 23. Enrollee stops chirping, A2 is chosen agent
    rect rgb(134,239,172)
    Note over E,A2: Step 23 status: On receiving the DPP Authentication Request from the proxy agent fronthaul on channel 36, the enrollee agent stopped chirping.
    end
    end

    rect rgb(220,252,231)
    Note over E,A2: From here on, all frames on A2's operating channel
    E->>A2: 24. DPP AuthResponse (public action frame)
    rect rgb(134,239,172)
    Note over E,A2: Step 24 status: DPP Authentication Response with Status OK is sent from the enrollee bSTA interface to the proxy agent's 5 GHz fronthaul AP.
    end
    A2->>C: 25. Proxied Encap DPP [AuthResponse]
    C->>A2: 26. Proxied Encap DPP [AuthConfirm]
    A2->>E: 27. DPP AuthConfirm
    rect rgb(248,113,113)
    Note over E,A2: Step 27 failure: Enrollee agent received the DPP AuthConfirm frame but failed to decrypt and authenticate the wrapped data.
    end
    Note over E,C: DPP Authentication not completed in this trace
    end
    rect rgb(243,232,255)
    E->>A2: 28. DPP Configuration messages
    A2->>C: 28. Proxied Encap DPP (config exchange)
    Note over E,C: DPP Configuration not reached in this trace
    end
    rect rgb(254,226,226)
    C->>A1: 29. Chirp Notification (stop CCE / abort onboarding)
    C->>A2: 29. Chirp Notification
    Note over E,C: DPP Onboarding Attempt Complete
    end
```

## Step table

| Step | From → To | Message / Action | Type | My notes |
|---|---|---|---|---|
| 0 | Controller → Agents | DPP CCE Indication [enable CCE] (optional, a priori) | unicast | |
| 1 | User → Enrollee | Power on, DPP onboarding mode; may scan for CCE channels and chirp | – | |
| 2 | User → Mobile App | Launch onboarding app | – | |
| 3 | Mobile App | Read bootstrap info {PubKey, mac, channelList X,Y, DPP V2} | – | DPP URI currently generated with `C:81/12` and `M:` set to the `mesh_backhaul_2g` interface MAC. Required: use the `mesh_sta_5g` interface MAC for `M:` and `C:115/44,124/149`. |
| 4 | User → Mobile App | Send scanned info | – | |
| 5 | Mobile App → Controller | DPP URI, indicates DPP V2 | – | A data element is used to bootstrap the enrollee DPP URI in the configurator. |
| 6 | Controller | If CCE not advertised, instruct agents once URI received | – | |
| 7 | Controller → Agents | DPP CCE Indication [enable CCE] | unicast | CCE is currently enabled on backhaul VAPs. Required by the specification: enable CCE on fronthaul VAPs instead. |
| 8–9 | A1, A2 → Enrollee | Beacons with CCE | broadcast | CCE beacons are available on channel 36; channel 36 is valid for DPP, and channel 44 is not mandatory. |
| 10 | Enrollee | No DPP msg; rescan, new channelList incl. A1/A2 channels (may initially find no CCE channels, re-scan, chirp again) | – | Channel list generation fails when `mesh_backhaul_25` is used. The channel list is generated when `mesh_sta_5g` is used. |
| 11 | Enrollee → A1 | Chirp on A1 channel, H(chirp+PubKey) | broadcast | Fixed: chirps are sent on channel 36 (5180 MHz) using VAP index 15 (`mesh_sta_5g`). |
| 12 | A2 | Idle | – | |
| 13 | A1 | Listens for chirp on operating channel | – | |
| 14 | A1 → Controller | Proxied Encap DPP [Presence Announcement] | unicast | |
| 15 | Enrollee | Listens 2 s | – | |
| 16 | Enrollee | No AuthRequest; next channel | – | |
| 17 | Controller → A1 | Response/ack | unicast | |
| 18 | Controller → All Agents | Proxied Encap DPP [AuthRequest + H(chirp+PubKey)]; agent with matching chirp sends it | unicast | |
| 19 | Enrollee → A2 | Chirp on A2 channel, H(chirp+PubKey) | broadcast | |
| 20 | A2 | Chirp received | – | |
| 21 | Enrollee | Listens 2 s | – | |
| 22 | A2 → Enrollee | DPP AuthRequest (Hash(PubKey)) | unicast | |
| 23 | Enrollee | Received AuthRequest, stops chirping; A2 chosen | – | On receiving the DPP Authentication Request from the proxy agent fronthaul on channel 36, the enrollee agent stopped chirping. |
| 24 | Enrollee → A2 | DPP AuthResponse (public action frame) | unicast | DPP Authentication Response with Status OK is sent from the enrollee bSTA interface to the proxy agent's 5 GHz fronthaul AP. |
| 25 | A2 → Controller | Proxied Encap DPP [AuthResponse] | unicast | |
| 26 | Controller → A2 | Proxied Encap DPP [AuthConfirm] | unicast | |
| 27 | A2 → Enrollee | DPP AuthConfirm | unicast | Enrollee agent received the DPP AuthConfirm frame but failed to decrypt and authenticate the wrapped data. |
| – | | **DPP Authentication Complete** | | |
| 28 | Enrollee ↔ A2 ↔ Controller | DPP Configuration; agent proxies Encap DPP | unicast | |
| – | | **DPP Configuration Complete** | | |
| 29 | Controller → Agents | Chirp Notification (stop CCE / abort onboarding) | unicast | |
| – | | **DPP Onboarding Attempt Complete** | | |

## Key points (§5.3.1)

- Controller = DPP Configurator (Initiator); Enrollee = Responder.
- Proxy Agent translates between 802.11 DPP frames and Proxied Encap DPP CMDUs, and matches the hash in the DPP Chirp Value TLV with received Presence Announcements.
- After configuration: Enrollee configures its bSTA, connects to the bBSS, runs AP-Autoconfig Search, DPP Network Introduction (1905 connectors), establishes the 1905 PMK, then the 4-way handshake.

## Notes

- DPP URI currently generated with `C:81/12` and `M:` set to the `mesh_backhaul_2g` interface MAC. Required: use the `mesh_sta_5g` interface MAC for `M:` and `C:115/44,124/149`.
- CCE is currently enabled on backhaul VAPs. Required by the specification: enable CCE on fronthaul VAPs instead.
- CCE beacons are available on channel 36. Channel 36 is valid for DPP; channel 44 is not mandatory for steps 8–9.
- Channel list generation fails when `mesh_backhaul_2g` is used. The channel list is generated when `mesh_sta_5g` is used.
- Step 11 is fixed: chirps are sent on channel 36 (5180 MHz) using VAP index 15 (`mesh_sta_5g`).
- Step 23 is confirmed: on receiving the DPP Authentication Request from the proxy agent fronthaul on channel 36, the enrollee agent stopped chirping.
- Step 24 status: the enrollee sends a DPP Authentication Response with Status OK from its bSTA interface to the proxy agent's 5 GHz fronthaul AP.
- Step 27 failure: the enrollee agent received the DPP AuthConfirm frame but failed to decrypt and authenticate the wrapped data.
