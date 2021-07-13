# WiLDNet: Design and Implementation of High Performance WiFi Based Long Distance Networks
Authors: Rabin Patra, Sergiu Nedevschi, Sonesh Surana, Anmol Sheth, Lakshminarayanan Subramanian, Eric Brewer  
Publication Year: 2007  
Location of Full PDF on Monsoon: [/scratch/jfg95/papers/wildnet.html](https://ondemand.hpc.nau.edu/pun/sys/files/fs/scratch/jfg95/papers/wildnet.html)
# Second Pass Information
## Summary
Costs in deploying internet infrastructure are still prohibitively high for rural areas. Wi-Fi-based Long-Distance networks (WiLD) are a potential solution to reduce costs. Mesh networks use omnidirectional antennas with 1-2km range, but WiLD networks use high-gain directional antennas with 50-100km range (requires line-of-sight).

The 802.11 protocol has several shortcomings which greatly reduce the performance of WiLD networks, on the MAC layer. There are three problems the authors name:

1. link-level recovery mechanism causes low-utilization

2. frequent collisions occur in LR networks because of CSMA/CA failures

3. inter-link interference

Problem #1 is actually very simple, at LR you have longer wait times for packets, so a stop-and-wait procedure (think about the ACK loop) reduces utilization. Synchronizing pakcets help with #3, application-based parameter optimization helps with #2 and #3, there are other details in the text. They say a primary cause of interference were nearby Wi-Fi networks.

The researchers had projects developing a WiLD network for a location in Ghana and India. They use an on-campus test-bed for their WiLDNet prototype.

<INCOMPLETE (section 2.1.)>
## Further Reading
Authors cite this when discussing high cost ($3000/Mbps per month) for "cellular or satellite" coverage in rural areas:

Partnership for Higher Education in Africa. Securing the Linchpin: More Bandwidth at Lower Cost, 2006.

Authors cite this paper as also discussing WiLD:

L. Subramanian, S. Surana, R. Patra, M. Ho, A. Sheth, and E. Brewer. Rethinking Wireless for the Developing World. Hotnets-V, 2006.

Authors cite this paper when talking about 802.11 shortcomings:

B. Raman and K. Chebrolu. Design and Evaluation of a new MAC Protocol for Long-Distance 802.11 Mesh Networks. In ACM MOBICOM, Aug. 2005.

