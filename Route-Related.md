

Various commands related to non-symmetric flows.


Reply Direction Routing Behavior:

By default when performing route lookups for reply direction, the gate only considers routes through the same ingress interface used in the original direction in order to preserve session symmetry.

If either Auxiliary Sessions or Asymmetric Routing is enabled this behavior changes and steps through the following when determining the reply direction egress interface.
1. Policy Route Lookup
2. SDWAN Rules 
3. Routing Table 

[Policy Routing Enhancements for Traffic in Reply Direction](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Policy-Routing-Enhancements-for-Traffic-in-Reply/ta-p/201620)


### Asymmetric Routing

* Asymmetric Routing  (BAD) [article](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Differences-between-asymmetric-routing-and/ta-p/194040)
  * Global or Per VDOM
  * SYSTEM: set asymroute enable
  * Reduces security / AV/IPS less effective.
  * Gate becomes stateless firewall.


### Auxiliary Sessions

* Auxiliary Sessions [article](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Differences-between-asymmetric-routing-and/ta-p/194040) [article with SDWAN](https://community.fortinet.com/t5/FortiGate/Troubleshooting-Tip-Routing-Changes-and-SNAT-snat-route-change/ta-p/193787?externalID=FD40943)
  * System: 
    * set auxiliary-sessions enable|disable*
  * In ECMP where traffic in/out on different interfaces auxiliary sessions can fix issues with some (Which?) TCP traffic.
  * Reduces CPU impact since sessions can be offloaded.
  * Multi-session is enabled to match the various interfaces 

### TCP w/o SYN

* tcp-without-syn [article](https://community.fortinet.com/t5/FortiGate/Technical-Note-Enable-creation-of-TCP-session-on-the-firewall/ta-p/191772)
  * Session created with out initial syn (BAD)
  * Supports
    * Session table creation even without a SYN packet
    * Session synchronization to HA Slave
    * NP offloading

### TCP Anti-Replay

* anti-replay (packet replay / tcp sequence check) [article](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Anti-Replay-option-support-per-policy/ta-p/191435)
  * Global: config system global
    * disabled 
      * None:   Susceptible to SYN floods.
    * loose 
      * SYN, FIN, RST bit cannot appear in same packet.
      * Verifies RST packet sequence number, drops if sequence number is incorrect
    * strict*
      * All loose plus verifies SYN packet sequence is calculated correctly value for each new session.
      * Prevents SYN flooding

### RPF Checks

* RPF Checks [article](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Reverse-path-forwarding-check-not-working-for/ta-p/230015)
  * Applies to packets in original direction / not reply direction
  * Loose*
    * Any feasible route
  * Strict
    * Best route only
  * set src-check disable  (Per Interface)

### Session Route Preservation

* Preserve Session Routes [article](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Enabling-the-preserve-session-route/ta-p/197976)
  * Configured per interface
    * set preserve-session-route 
  * enable
    * Session not marked dirty so no route lookup and session egress interface is maintained along with next hop.
  * disable*
    * Session marked dirty / route lookup performed for new outgoing interface.

### Session SNAT Routing

- SNAT Route Changes [article](https://community.fortinet.com/t5/FortiGate/Troubleshooting-Tip-Routing-Changes-and-SNAT-snat-route-change/ta-p/193787?externalID=FD40943)
  - Configured globally
    - set snat-route-change enable|disable
  - enable
    - Behave like non-SNAT sessions.
    - Session flagged as dirty
    - Session does route lookups on next in/out packet
    - RPF checked again in original direction
  - disable*
    - Session is sticky after routing change.