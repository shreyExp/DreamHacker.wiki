The easiest way to test the system is to run it in the simulation mode. This can be done by passing the `-s 1` argument to `drmhk` program.
The simulation generates a synthetic bpm triangular waveform. It can be seen that whenever the bpm goes below the threshold,and after waiting for a certain time to make sure that the subject has slept, the sleep parameter is set to `True`, which starts the audio.
Below is the graph when delay is set to two second (default). As one can see there is a time difference between the event of
BPM going below the threshold and sleep value rise. This delay, in real scenarios must be around half an hour or more than that, to ensure
the person is asleep.

![Analysis Graph](https://github.com/shreyExp/DreamHacker/blob/master/images/analysis.png)

__Figure:__ Graph Showing Systems response to simulated BPM with delay = 2 seconds.

The below graph is plotted with `-w 0` parameter.
![Analysis Graph Two](https://github.com/shreyExp/DreamHacker/blob/master/images/analysis2.png)

__Figure:__ Graph Showing Systems response to simulated BPM with delay = 0 second.