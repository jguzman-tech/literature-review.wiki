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

Some propose using integrals to better represent performance over a period of time instead of at a particular instead using this integral: x^{end} = integral(1 - x(t)) from 0 to t^{end}

All of the above metrics may be calculated using a web browser, but may not accurately represent the user experience. To map QoS metrics to QoE, we may use an expert model, or an ML model.

The ITUT model attempts to map a QoS metric to QoE using this formula:

QoE(x) = alpha*log(x) + gamma

While the IQX model uses this formula:

QoE(x) = alpha * e ^{-Beta * x} + gamma.

The authors attempt to estimate ATF using [this code](https://github.com/TeamRossi/ATF-chrome-plugin). They explain that the software estimates ATF based on how long it takes for DOM and all dependent objects that would be loaded into a browser fitting their screen resolution, there is no graphical processing, only analysis of load times.

The authors also in their methods section evaluate the Pearson correlation of each QoS metric to QoE, as measured from a previously collected database.

The authors found that the exponential expert model gave the best correlations when using ATF as the QOS metric. The authors used three ML algorithms to attempt to beat the expert models: SVR, CART, and BOOST. Yet none of these seemed to give any improvement when predicting. CART and BOOST underperformed the fitted expert model significantly, and SVR barely matched it.

The authors found improvement in terms of Root Mean Squared Error (RMSE), when matching the models to each page, instead of having a model for all pages. It would not be feasible to calculate an ML model for every web page, instead maybe a subset of the most popular web pages.

The main contributions of this paper:

1. implementing software to efficiently approximate ATF
2. compiling user feedback on 9,000 page requests
3. systematic comparison of QoS to QoE mapping


## Further Reading
The authors provide a link to their chrome plugin [here](https://github.com/TeamRossi/ATF). They mention a paper by [Gao et al](https://dl.acm.org/doi/abs/10.1145/3098603.3098606) as important because it tries to use machine learning to predict user A/B test scores.

Review these papers talking about mapping QoS -> QoE, these are supposed to be more established papers, may want to review who has built upon this work in recent years:

M. Fiedler, T. HoBfeld, et al. A generic quantitative relationship between quality
of experience and quality of service. IEEE Network, 24(2):36, 2010.

ITU-T. Estimating end-to-end performance in ip networks for data application.,
2014.

The authors cite this paper when discussing the importance of integrals of QoS for QoE estimation:

Q. Gao, P. Dey, et al. Perceived performance of top retail webpages in the wild:
Insights from large-scale crowdsourcing of above-the-fold qoe. In Proc. ACM
Internet-QoE workshop. 2017

