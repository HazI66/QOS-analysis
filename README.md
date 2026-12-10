# QoS Network Analysis (ETSI TIPHON)

Multi-run Wireshark packet captures, ETSI TIPHON QoS evaluation notebook, and verified Cisco Packet Tracer enterprise topology for Computer Networks coursework at Universitas Sriwijaya.

Authors: Haziratul Qudsi, Bening Aulia
Target host: `unsri.ac.id` (`103.121.159.3`)

## Repository Structure

```
data/
  morning_run1..3_packets.csv    Wireshark packet captures (Morning, 3 runs, 1x DL)
  afternoon_run1..3_packets.csv  Wireshark packet captures (Afternoon, 3 runs, 2x DL)
  night_run1..3_packets.csv      Wireshark packet captures (Night, 3 runs, 4x DL)
  icmp_rtt_all.csv               Per-packet ICMP RTT log (1,112 probes across 9 runs)
  qos_runs.csv                   Per-run QoS metrics (9 runs)
  qos_summary.csv                Aggregated scenario summary (mean, SD, TIPHON index)
notebook/
  qos_tiphon_analysis.ipynb      QoS verification, TIPHON scoring, and charts
topology/
  uas_jarkom.pkt                 Cisco Packet Tracer simulation (Multi-VLAN, LACP, OSPF, DiffServ QoS)
  topology.png                   Diagram exported directly from Packet Tracer
figures/
  tiphon_index_comparison.png
  delay_vs_packet_loss.png
```

## Summary of Measured QoS (Mean across 3 Runs per Scenario)

| Metric | Morning (1x DL) | Afternoon (2x DL) | Night (4x DL) |
| :--- | :---: | :---: | :---: |
| Throughput (Mbps) | 7.57 (+/- 5.41) | 14.13 (+/- 12.20) | 0.67 (+/- 0.19) |
| Packet Loss (%) | 12.81% (+/- 6.60) | 1.07% (+/- 1.22) | 2.67% (+/- 2.44) |
| Avg Output Delay (ms) | 208.61 (+/- 9.22) | 188.39 (+/- 84.40) | 119.97 (+/- 40.42) |
| Min - Max Delay (ms) | 43.82 - 606.75 | 45.90 - 1,702.22 | 43.93 - 574.90 |
| Jitter (ms) | 126.89 (+/- 12.68) | 73.50 (+/- 14.29) | 66.19 (+/- 32.38) |
| Mean TCP Retrans / Run | 245.0 | 478.0 | 164.7 |
| TIPHON Index (0-4) | 2.50 (Medium) | 3.25 (Good) | 3.50 (Good) |

## TIPHON Scoring Rubric

| Parameter | Very Good (4) | Good (3) | Medium (2) | Poor (1 / 0) |
| :--- | :---: | :---: | :---: | :---: |
| Throughput (Kbps) | > 100 | 75 - 100 | 50 - 75 | < 50 (1) |
| Packet Loss (%) | 0% | 1% - 3% | 4% - 15% | 16% - 25% (1), > 25% (0) |
| Output Delay (ms) | < 150 | 150 - 300 | 300 - 450 | > 450 (1) |
| Jitter (ms) | 0 | 1 - 75 | 76 - 125 | 126 - 225 (1) |

Index categories: `3.80 - 4.00` Very Good, `3.00 - 3.79` Good, `2.00 - 2.99` Medium, `1.00 - 1.99` Poor.

## Packet Tracer Topology

`topology/uas_jarkom.pkt` models a segmented enterprise design verified end-to-end in Cisco Packet Tracer 9.0.0:
- Multi-VLAN segmentation (VLAN 10, VLAN 20, VLAN 30) with Router-on-a-Stick on `R1-GW`
- LACP EtherChannel (`Po1(SU)`) bundling `Fa0/3` and `Fa0/4` between `SW1-DIST` and `SW2-ACC`
- Centralized DHCP relay (`192.168.30.2/24`, VLAN 30)
- OSPF Area 0 dynamic failover across `R1-GW`, `R2-ISP1`, and `R3-ISP2` (6/6 FULL adjacencies)
- Outbound DiffServ QoS (`POLICY-QOS-WAN`, DSCP EF LLQ `priority 512` + `fair-queue`) on `R1-GW` WAN links

![Topology](topology/topology.png)

## Running the Notebook

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook notebook/qos_tiphon_analysis.ipynb
```
