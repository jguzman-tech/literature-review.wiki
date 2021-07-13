# Narrowing the gap between QoS metrics and Web QoE using Above-the-fold metrics
Authors: Diego da Hora, Alemnew Asrese, Vassilis Christophides, Renata Teixeira, Dario Rossi  
Publication Year: 2018  
Location of Full PDF on Monsoon: [/scratch/jfg95/papers/atfqoe18-author.pdf](https://ondemand.hpc.nau.edu/pun/sys/files/fs/scratch/jfg95/papers/atfqoe18-author.pdf)
# Second Pass Information
## Summary
The main approach that researchers take to measure After-The-Fold (ATF) time and SpeedIndex is taking screenshots of the web page as it loads, which is expensive. One of the contributions the authors make is a way to estimate ATF via a Chrome Plugin.

The authors define many QoS metrics:

TTFB - Time To First Byte
TTFP - Time To First Painted (object)
PLT - Page Load Time
DOM - JavaScript DOM parsing time
VisualComplete - Time for browser to display full page

After-The-Fold (ATF) time was defined by google as the time it takes to render the visible part of the web page in a browser. Which is more complex to measure.

<INCOMPLETE>
## Further Reading
The authors provide a link to their chrome plugin [here](https://github.com/TeamRossi/ATF). They mention a paper by [Gao et al](https://dl.acm.org/doi/abs/10.1145/3098603.3098606) as important because it tries to use machine learning to predict user A/B test scores.
