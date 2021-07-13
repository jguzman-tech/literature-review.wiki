# Long Distance Wireless Mesh Network Planning: Problem Formulation and Solution
Authors: Sayandeep Sen and Bhaskaran Raman  
Publication Year: 2007  
Location of Full PDF on Monsoon: [/scratch/jfg95/papers/1242572.1242693.pdf](https://ondemand.hpc.nau.edu/pun/sys/files/fs/scratch/jfg95/papers/1242572.1242693.pdf)
# Second Pass Information
## Summary

802.11-based long range networks have been proposed in many different papers in order to cheaply provide internet access to rural areas. Cost is still the primary limitation of deployment. Better network planning can significantly reduce costs, as ad-hoc deployment reduces the cost efficiency and reliability of a network.

A cost optimization algorithm can be used to improve network planning.

They define three constraints for the algorithm:

1. application throughput

2. max transmitter power output, and min received power by receivers

3. interference constraints

four variables to be calculated:

1. multi-hop network topology

2. tower heights (influences cost)

3. type and orientation of each antenna

4. transmit power of the radios

Given a set of villages with a nearest landline node (i.e. optical fiber) the algorithm must calculate the four above variables which best satisfy the three constraints.

Variable #1 is solved by a "branch-and-bound algorithm", #2 and #3 are linear programming problems, and #4 is solved by a heuristic algorithm. 

Note that coverage saturation for the region is not required here, as it would be for a cellular network. The requirement is access as specific village locations.

Tower heights are dependent on geography, link-length, and network topology. Since multiple links may occupy one tower.

The application level throughput is dependent on the physical layer speed. A link may have a higher speed than what an application on an end-user device could possibly access.

They show some visuals of the results at different steps. The results don't mean much to the reader without context, but are good in understanding how the solver works.


## Further Reading

Two papers that argue for the use of long range wifi:

Pravin Bhagwat, Bhaskaran Raman, and Dheeraj Sanghi.
Turning 802.11 Inside-Out. In HotNets-II, Nov 2003

Eric Brewer, Michael Demmer, Bowei Du, Kevin Fall,
Melissa Ho, Matthew Kam, Sergiu Nedevschi, Joyojeet Pal,
Rabin Patra, and Sonesh Surana. The Case for Technology
for Developing Regions. IEEE Computer, 38(6):25-38, June
2005.

Citation for link constraints, probably more technically detailed, and you should try to find more modern sources as 802.11b is a bit old:

Kameswari Chebrolu, Bhaskaran Raman, and Sayandeep
Sen. Long-Distance 802.11b Links: Performance
Measurements and Experience. In MOBICOM, 2006. To
appear

Authors make the interesting point that research often involves pilot programs, but efforts should be made to keep these networks alive to help people, they use this citation:

S. Surana, R. K. Patra, S. Nedevschi, M. Ramos,
L. Subramanian, Y. Ben-David, and E. A. Brewer. Beyond
Pilots: Keeping Rural Wireless Networks Alive. In
Proceedings of USENIX/ACM NSDI, 2008.

Papers involving alternative planning tools:

G. Bernardi, M. K. Marina, F. Talamona, and D. Rykovanov.
Increase: A tool for incremental planning of rural fixed
broadband wireless access networks. In 2011 IEEE
GLOBECOM Workshops (GC Wkshps), 2011.

S. Hurley, S. Allen, D. Ryan, and R. Taplin. Modelling and
planning fixed wireless networks. Wireless Networks,
16(3):577-592, Apr. 2010.
