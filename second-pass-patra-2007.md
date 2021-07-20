# WiLDNet: Design and Implementation of High Performance WiFi Based Long Distance Networks
Authors: Rabin Patra, Sergiu Nedevschi, Sonesh Surana, Anmol Sheth, Lakshminarayanan Subramanian, Eric Brewer  
Publication Year: 2007  
Location of Full PDF on Monsoon: [/scratch/jfg95/papers/wildnet.pdf](https://ondemand.hpc.nau.edu/pun/sys/files/fs/scratch/jfg95/papers/wildnet.pdf)
# Second Pass Information
## Summary
Costs in deploying internet infrastructure are still prohibitively high for rural areas. Wi-Fi-based Long-Distance networks (WiLD) are a potential solution to reduce costs. Mesh networks use omnidirectional antennas with 1-2km range, but WiLD networks use high-gain directional antennas with 50-100km range (requires line-of-sight).

The 802.11 protocol has several shortcomings which greatly reduce the performance of WiLD networks, on the MAC layer. There are three problems the authors name:

1. link-level recovery mechanism causes low-utilization

2. frequent collisions occur in LR networks because of CSMA/CA failures

3. inter-link interference

Problem #1 is actually very simple, at LR you have longer wait times for packets, so a stop-and-wait procedure (think about the ACK loop) reduces utilization. Synchronizing pakcets help with #3, application-based parameter optimization helps with #2 and #3, there are other details in the text. They say a primary cause of interference were nearby Wi-Fi networks.

The researchers had projects developing a WiLD network for a location in Ghana and India. They use an on-campus test-bed for their WiLDNet prototype.

Unlike Wi-Fi WiLD networks use multi-hop links. The Akshaya Network is one of the largest deployments of a WiLD network.

Several of the links to public websites in the references section are broken, but searchable, likely because this paper is 14 years old now.

The researchers have three test environments:

1. campus testbed

2. wireless channel emulator (simulation)

3. indoor multi-hop testbed

The researchers further explain the improvements they made to 802.11:

1. bulk packet acknowledgments: this is a fundamental networking concept, using a sliding window and allowing bursts of packets and acks will greatly improve link utilization when the travel time is longer as it in WiLDNet.

2. designing TDMA on lossy channels: the researchers improve on 2P which was created by another work by adding a synchronization requirement, necessary because some links experience losses up to 40%

3. adaptive loss recovery: there are really only two solutions to correcting errors, either sending redundant packets or error correcting codes, the researchers use a combination of both, they use error correcting codes and when a burst of losses are detected it'll increase redundant packet sends, essentially they use a 200ms moving average so spikes will be detected very quickly

The researchers discuss the flow of their implementation, and the timing issues they ran into. These issues could be mitigated by faster CPUs.

The changes to 802.11 showed clear improvements in terms of throughput on a single-link, when the distances between nodes increased to >100km, tested via simulation. WiLDNet also shows improvement when loss rates were high, but not to a great extent as they got >30% loss rates in the experiment, the researchers claim that the click framework is a bit too high level, and that a firmware implementation of proposed improvements may perform better (timing), they tested in both indoor and outdoor testbeds.

The researchers discuss tradeoffs for different parameters, such as the number of retransmissions, slot size (related to costs of switching from sending/receiving, and the FEC parameter (for error correction codes).

The researchers say they'll implement the discussed improvements of 802.11 to their site in Ghana.
## Further Reading
Authors cite this when discussing high cost ($3000/Mbps per month) for "cellular or satellite" coverage in rural areas:

Partnership for Higher Education in Africa. Securing the Linchpin: More Bandwidth at Lower Cost, 2006.

Authors cite this paper as also discussing WiLD:

L. Subramanian, S. Surana, R. Patra, M. Ho, A. Sheth, and E. Brewer. Rethinking Wireless for the Developing World. Hotnets-V, 2006.

Authors cite this paper when talking about 802.11 shortcomings, several times:

B. Raman and K. Chebrolu. Design and Evaluation of a new MAC Protocol for Long-Distance 802.11 Mesh Networks. In ACM MOBICOM, Aug. 2005.

This work is likely dated, but the authors cite this when talking about the click framework for their implementation:

E. Kohler, R. Morris, B. Chen, J. Jannotti, and M. F. Kaashoek. The Click Modular Router. ACM Transactions on Computer Systems, 18(3):263-297, Aug. 2000.

Look for papers that cited this work and especially how the researchers developed it further.
