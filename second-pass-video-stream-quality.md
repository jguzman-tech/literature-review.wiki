# Video Stream Quality Impacts Viewer Behavior: Inferring Causality Using Quasi-Experimental Designs
Authors: S. Shunmuga Krishnan and Ramesh K. Sitaraman  
Publication Year: 2013  
Location of Full PDF on Monsoon: [/scratch/jfg95/papers/<filename>](https://ondemand.hpc.nau.edu/pun/sys/files/fs/scratch/jfg95/papers/<filename>)
# Second Pass Information
## Summary
The authors claim they are the first to establish a causal relationship between video stream quality and user behavior. A major concern of CDNs is how to increase user engagement, video stream quality is a factor. QED is a common method of inferring causality, emanating from social and medical sciences.

There are three states to a video view: startup, play, rebuffer. The rebuffer state indicates that the video is paused so that the buffer bar can be refilled. The authors define four stream-quality metrics: failures, startup delay, average bitrate, and normalized rebuffer delay. They are self-explanatory, but failures indicates that the view fails due to problems with the network or content (server-side error). The three user behavior metrics are: abandonment, engagement, and repeat viewers. Abandonment only applies to users who leave during the startup state of a video.

The data is sourced from 12 content providers which use the Akamai CDN, over a period of 10 days. It captures 23 million views from 6.7 million unique viewers.

A threat to causal determination is the presence of confounding variables. But the authors claim to account for all confounding variables. Such as content, connection type, and geography. The authors perform "matched design" QED. The authors use the non-parametric sign test to statistically determine the significance of results, after forming a QED experiment, and determining H0. The authors say that care needs to be taken that all confounding variables are easily measurable, otherwise it poses a "risk" to causal conclusions. They also say that it's impossible to determine causality, but that their methods significantly "increases the confidence of a causal conclusion". For practical purposes these methods make sense.

The authors test three assertions in their methods for "viewer abandonment":

Assertion 5.1: "An increase in startup delay causes more abandonment of viewers"

Assertion 5.2: "Viewers are less tolerant of startup delay for short videos in comparison to longer videos."

Assertion 5.3: "Viewers watching videos on a better connected computer or device have less patience for startup delay and so abandon sooner."

These relationships seem clear after doing some basic kendall tau correlations and graphing the x-y variables. But they come up with a causal conclusion for each as well, except for assertion 5.1, no explanation was given maybe because it was too obvious?

The authors test one assertion in their methods for "viewer engagement":

Assertion 6.1: "An increase in (normalized) rebuffer delay can cause a decrease in play time"

The method was similar to that of "viewer abandonment" in the QED step, they categorize the numerical x value, and then create a net outcome metric, which they feed into a non-parametric sign test. They saw extremely low p-values when doing the sign test.

The authors test one assertion in their methods for "repeat viewership":

Assertion 7.1: "A viewer who experienced a failed visit is less likely to return to the content provider's site to view more videos within a specified time period than a similar viewer who did not experience a failed visit."

The methods in section 7.1 were essentially the same.

My comment is why they only tested these assertions, is it not the case that any streaming metric has a material effect on every user engagement metric?
## Further Reading
- For more info on Matched Design QED: [Causal Discovery in Social Media Using Quasi-Experimental Designs](https://dl.acm.org/doi/pdf/10.1145/1964858.1964859)
- Abandonment study from 2006: [Akamai And JupiterResearch Identify '4 Seconds' As The New Threshold Of Acceptability For Retail Web Page Response Times](https://www.akamai.com/us/en/about/news/press/2006-press/akamai-and-jupiterresearch-identify-4-seconds-as-the-new-threshold-of-acceptability-for-retail-web-page-response-times.jsp)
- Abandonment study from 2012: [For Impatient Web Users, an Eye Blink Is Just
Too Long to Wait](https://www.immagic.com/eLibrary/ARCHIVES/GENERAL/GENPRESS/N120229L.pdf)
- Study of engagement using Akamai: [A Case for a Coordinated Internet Video Control Plane](https://dl.acm.org/doi/pdf/10.1145/2342356.2342431)
