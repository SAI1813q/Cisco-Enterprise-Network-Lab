# Troubleshooting Lab Worksheet

These are controlled fault-injection exercises for a **copy** of `Enterprise-Network-Completed.pkt`. The scenarios are planned tests; do not describe them as completed until you have introduced the fault, captured the actual output, corrected it and retested.

## 1. Native VLAN mismatch

**Introduce:** Configure a different native VLAN on one end of a trunk than on the other end.

**Expected symptom:** A native VLAN mismatch message may appear; untagged traffic may be placed into different VLANs at the two ends.

**Diagnose:**
```cisco
show interfaces trunk
show interfaces <interface-id> switchport
show logging
```

**Fix:** Configure the same native VLAN at both ends. In a production design, use an unused native VLAN and explicitly configure static trunks.

**Verify:** Confirm matching native VLAN IDs, expected allowed VLANs and successful connectivity for the intended tagged VLANs.

## 2. OSPF area mismatch

**Introduce:** Change the OSPF area on one end of a routed link while leaving the peer in its original area.

**Expected symptom:** The OSPF neighbor does not reach FULL and routes learned through that adjacency are absent.

**Diagnose:**
```cisco
show ip ospf neighbor
show ip ospf interface
show ip protocols
show ip route ospf
```

**Fix:** Restore the intended matching area assignment and check subnet mask, hello/dead timers, authentication and network type.

**Verify:** Confirm the neighbor reaches FULL and expected OSPF routes appear.

## 3. ACL sequence/order error

**Introduce:** Insert a broad deny ACE before a specific permit that should allow a test flow.

**Expected symptom:** The intended traffic is denied because ACL processing is first-match.

**Diagnose:**
```cisco
show access-lists
show ip interface
```

**Fix:** Reorder the ACL using sequence numbers so specific permits precede broader denies. Confirm the ACL is applied in the intended direction on the correct interface.

**Verify:** Test both a permitted flow and a flow that should remain denied; inspect ACL hit counters.

## Evidence record template

For each exercise, add a dated section below with:

- **Topology/device/interface:**
- **Baseline state and test:**
- **Fault introduced:**
- **Observed symptom:** paste actual CLI output or add a screenshot.
- **Diagnosis:** commands run and what they showed.
- **Correction:** exact configuration commands.
- **Verification:** actual post-fix output and connectivity test.
- **Learning:** what the failure taught you.

No test result is claimed by this worksheet alone.