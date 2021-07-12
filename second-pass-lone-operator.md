# Helping the Lone Operator in the Vast Frontier
Authors: Thomas Potsch, Paul Schmitt, Jay Chen, and Barath Raghavan  
Publication Year: 2016  
Location of Full PDF on Monsoon: [/scratch/jfg95/papers/3005745.3005757.pdf](https://ondemand.hpc.nau.edu/pun/sys/files/fs/scratch/jfg95/papers/3005745.3005757.pdf)
# Second Pass Information
## Summary

"The key challenge here [in planning networks in remote locations] is the mismatch between the resources of these small operators and the complexity of their network planning"

"Frontier" networks tend to be operated by lone operators. The paper refers to small operators as lone operators, but why is it that lone operators tend to work in these remote frontier locations? Why aren't the larger established providers targeting these zones, not enough market incentive?

Authors acknowledge that universal internet access is as much an economic as it is a technical problem. "Internet is a basic human right."

The authors claim that internet access has gotten worse in some rural areas, and they claim that lone operators will provide access to the last people overlooked by large operator. Since lone operators often have a personal stake in providing the best coverage.

Typically, large operators provide the internet backbone, and cloud providers create the data centers. Lone operators face additional challenges in acquiring the financial and political capital to build the internet infrastructure.

The researchers perform a case study, on an 50km by 20km region without any internet connectivity. They used directional Wi-Fi a "natural choice". A lot of the work is in planning the best points, considering line-of-sight, power availability, and negotiating with property owners. They mostly used unlicensed bands in the 5 GHz spectrum. After 6 months, the network consisted of 6 sites, and 50 users. It took another 5 years to develop the network to serve most of the inhabitants.

The paper gives a brief overview of different types of networks. Frontier networks are characterized by their association with rural areas, and small operators. These operators drift to ad-hoc methods because of the complexity of choice in planning a network.

Automated planning tools would be of great help to lone operators. There should be a set of parameters that an operator sets, and the tool would be able to plan the network architecture. 

The authors say that a theoretical overview would not be a novel enough contribution, and that they cannot feasibly solve this complex problem with a robust implementation. Instead they aim to provide a prototype that will at least provide a substantial benefit, in terms of automated planning.

The tool flows as follows:

1. rasterize all possible tower locations, using an equi-distant heuristic

2. calculate "viewshreds", locations that are visible from all other locations (geography plays a big role here), create edges between these locations thus creating an undirected graph

3. use cost for weight between edges

4. use a Steiner Tree Calculation, to cover all desired service locations with a minimum weight

They claim the runtime of the viewshreds was 40 minutes on a single computer, improvements would increase the time complexity by orders of magnitude. There are risks to using this method, because of changing variables outside of a lone operator's control (paper gives changing land rights as an example). The theory of a Steiner Tree calculation is simplistic, an operator may want redundant links for example, which is not optimal in this design.


## Further Reading
Paul Schmitt is second author, if this is a good read you may want to go back to his thesis.

The researchers cited heywhatsthat.com as a tool they used for rudimentary line-of-sight determinations. (Identifying local high points in terms of i.e. ideal hilltops.)

The researchers cited the following paper when saying that there are multiple NP-Hard problems involved in network planning: 

C. Peng, H. Zheng, and B. Y. Zhao. Utilization and fairness
in spectrum assignment for opportunistic spectrum access.
Mobile Networks and Applications, 11(4):555-576, 2006.

These are more seminal papers on increasing internet availability in rural areas, may be more policy oriented:

E. Brewer, M. Demmer, B. Du, M. Ho, M. Kam,
S. Nedevschi, J. Pal, R. Patra, S. Surana, and K. Fall. The
case for technology in developing regions. IEEE Computer,
38(6), 2005.

S. M. Mishra, J. Hwang, D. Filippini, T. Du, R. Moazzami,
and L. Subramanian. Economic analysis of networking
technologies for rural developing regions. In 1st Workshop
on Internet and Network Economics, Dec 2005, 2005.

The authors cite this paper as being most similar to their own:

S. Sen and B. Raman. Long distance wireless mesh network
planning: problem formulation and solution. In Proceedings
of the 16th international conference on World Wide Web,
pages 893-902. ACM, 2007.

The above should be a good read too, it's actually already in your list, but you've only done a first pass so far on it.

The authors cite these two papers as presenting alternative planning models (should be great future reads):

G. Bernardi, M. K. Marina, F. Talamona, and D. Rykovanov.
Increase: A tool for incremental planning of rural fixed
broadband wireless access networks. In 2011 IEEE
GLOBECOM Workshops (GC Wkshps), 2011.

S. Hurley, S. Allen, D. Ryan, and R. Taplin. Modelling and
planning fixed wireless networks. Wireless Networks,
16(3):577-592, Apr. 2010
