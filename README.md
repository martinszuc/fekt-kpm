# LTE network simulation in ns-3

Semester project and lab work for the KPM course. The project simulates an LTE network with
VoIP traffic in ns-3 3.39 and measures how mobility, scheduler, area size, path loss and codec change throughput,
latency, packet loss and jitter. Full report: [KPM-project-martin-szuc.pdf](project/KPM-project-martin-szuc.pdf)
(30 pages), also attached to the release.

Setup: several eNodeBs and UEs behind a packet gateway, a remote host sending VoIP with OnOff applications.

<p>
  <img src="figures/topology.png" width="32%" alt="Simulated topology">
  <img src="figures/netanim.png" width="64%" alt="NetAnim view of the simulation area">
</p>

## What the simulations showed

- Moving UEs (RandomWaypoint) have unstable throughput, stationary ones are flat
- Round Robin, Proportional Fair and Time Division Fairness showed minimal differences in the tested scenarios
- Larger areas and higher path loss exponents degrade performance through signal attenuation
- G.711 gives the best throughput at the cost of bandwidth, G.729 balances efficiency and quality

<p>
  <img src="figures/codec-throughput.png" width="49%" alt="Throughput by VoIP codec">
  <img src="figures/codec-latency.png" width="49%" alt="Latency by VoIP codec">
</p>

## Labs

`lab4` to `lab7` hold the ns-3 sources and Wireshark / simulation screenshots, the assignments are in
`kpm-lab-*-assigment.md`. The project code is `project/lte-voip-simulation.cc`; plots were made with
[lte-ns3-output-analyzer](https://github.com/martinszuc/lte-ns3-output-analyzer).
