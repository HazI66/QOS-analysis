# QoS Network Analysis (ETSI TIPHON)

Wireshark (`tshark`) packet captures, TIPHON QoS calculation notebook, and Cisco Packet Tracer enterprise topology for Computer Networks coursework at Universitas Sriwijaya.

Authors: Haziratul Qudsi, Bening Aulia
ICMP target host: `unsri.ac.id` (`103.121.159.3`)

## Repository Structure

```
data/
  TCP_session1_light.csv      TCP/TLS capture (Session 1 - Light Load)
  TCP_session2_medium.csv     TCP/TLS capture (Session 2 - Medium Load)
  TCP_session3_heavy.csv      TCP/TLS capture (Session 3 - Heavy Load)
  icmp_session1_light.csv     50-ping ICMP capture to unsri.ac.id (Session 1)
  icmp_session2_medium.csv    50-ping ICMP capture to unsri.ac.id (Session 2)
  icmp_session3_heavy.csv     50-ping ICMP capture to unsri.ac.id (Session 3)
notebook/
  qos_tiphon_analysis.ipynb   QoS metric calculation, TIPHON scoring, and plots
topology/
  uas_jarkom.pkt              Cisco Packet Tracer simulation (Multi-VLAN, LACP, OSPF, DiffServ QoS)
  topology.png                Diagram exported directly from Packet Tracer
figures/
  tiphon_index_comparison.png
  delay_vs_packet_loss.png
```

## Summary of Measured QoS

Three live Wi-Fi capture sessions were recorded using `tshark` during active HTTPS file downloads paired with 50 consecutive ICMP echo requests (`ping -n 50 unsri.ac.id`) per session.

| Metric | Session 1 (Light) | Session 2 (Medium) | Session 3 (Heavy) |
| :--- | :---: | :---: | :---: |
| Throughput (Mbps) | 7.25 | 5.95 | 7.35 |
| Throughput (Kbps) | 7,246.77 | 5,949.98 | 7,345.15 |
| Packet Loss (%) | 0.00% | 6.00% | 2.00% |
| Avg Output Delay (ms) | 170.70 | 128.33 | 138.47 |
| Min Output Delay (ms) | 52.27 | 57.48 | 47.88 |
| Max Output Delay (ms) | 435.15 | 376.76 | 456.50 |
| Jitter (ms) | 64.13 | 60.73 | 56.87 |
| TCP Retransmissions | 436 | 35 | 1,108 |
| TIPHON Index (0-4) | 3.50 (Good) | 3.25 (Good) | 3.50 (Good) |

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
