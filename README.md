# QoS Network Analysis (ETSI TIPHON)

Wireshark packet captures, TIPHON QoS calculation notebook, and Cisco Packet Tracer topology for Computer Networks coursework at Universitas Sriwijaya.

Authors: Haziratul Qudsi, Bening Aulia
Target host: `unsri.ac.id` (`103.121.159.3`)

## Repository Structure

```
data/
  TCP_pagi.csv             Wireshark TCP/TLS capture (morning)
  TCP_siang_unsri.csv      Wireshark TCP/TLS capture (afternoon)
  TCP_malam.csv            Wireshark TCP/TLS capture (night)
  icmp_pagi.csv            Wireshark ICMP ping capture (morning)
  icmp_siang.csv           Raw afternoon ICMP capture (semicolon-delimited)
  icmp_siang_clean.csv     Normalized comma-delimited afternoon ICMP capture
  icmp_malam.csv           Wireshark ICMP ping capture (night)
notebook/
  qos_tiphon_analysis.ipynb  QoS metric calculation, TIPHON scoring, and plots
topology/
  uas_jarkom.pkt           Cisco Packet Tracer enterprise simulation
  topology.png             Diagram of the simulated topology
figures/
  tiphon_index_comparison.png
  delay_vs_packet_loss.png
```

## Summary of Measured QoS

Evaluation covers three sessions (Morning, Afternoon, Night) on residential Wi-Fi toward `unsri.ac.id`.

| Metric | Morning | Afternoon | Night |
| :--- | :---: | :---: | :---: |
| Throughput (kbps) | 101.46 | 38.31 | 257.70 |
| Packet Loss (%) | 9.09% | 0.00% | 48.00% |
| Avg Output Delay (ms) | 93.16 | 65.25 | 62.66 |
| Min Output Delay (ms) | 90.12 | 33.07 | 56.23 |
| Max Output Delay (ms) | 97.39 | 138.58 | 65.51 |
| Jitter (ms) | 1.77 | 17.88 | 1.64 |
| TIPHON Index (0-4) | 3.25 (Good) | 3.00 (Good) | 2.75 (Medium) |

Notes on the raw captures:
- `icmp_siang.csv` was originally saved with `;` delimiters and multi-dot timestamps (e.g. `2.173.429`); the notebook normalizes this automatically and `icmp_siang_clean.csv` provides the cleaned version.
- `icmp_malam.csv` contains 79 ICMP requests total. To keep sample counts comparable to the 50-request afternoon session, the primary evaluation window uses the first 50 requests (24 lost = 48.00% loss). Full-capture numbers are also printed in the notebook.

## TIPHON Scoring Rubric

| Parameter | Very Good (4) | Good (3) | Medium (2) | Poor (1 / 0) |
| :--- | :---: | :---: | :---: | :---: |
| Throughput (kbps) | > 100 | 75 - 100 | 50 - 75 | < 50 (1) |
| Packet Loss (%) | 0% | 1% - 3% | 4% - 15% | 16% - 25% (1), > 25% (0) |
| Delay / RTT (ms) | < 150 | 150 - 300 | 300 - 450 | > 450 (1) |
| Jitter (ms) | 0 | 1 - 75 | 76 - 125 | 126 - 225 (1) |

Index categories: `3.80 - 4.00` Very Good, `3.00 - 3.79` Good, `2.00 - 2.99` Medium, `1.00 - 1.99` Poor.

## Packet Tracer Topology

`topology/uas_jarkom.pkt` models a segmented enterprise design intended to address the congestion and loss observed on a flat home network:
- Multi-VLAN segmentation (VLAN 10, VLAN 20, VLAN 30)
- LACP EtherChannel (`Po1`) between `SW1-DIST` and `SW2-ACC`
- Centralized DHCP relay (`192.168.30.2/24`, VLAN 30)
- OSPF Area 0 failover across dual ISP routers (`R2-ISP1`, `R3-ISP2`)
- Outbound DiffServ QoS (`POLICY-QOS-WAN`, DSCP EF prioritization)

![Topology](topology/topology.png)

## Running the Notebook

Requires Python 3 with `pandas`, `numpy`, and `matplotlib`:

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook notebook/qos_tiphon_analysis.ipynb
```
