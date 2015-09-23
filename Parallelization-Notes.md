Different algorithms supported by OPS have different concerns when in comes to parallelization. Here we discuss some of the challenges around parallelization of each algorithm.

Note that, of course, all methods can benefit from parallelization *within* the trajectory. The question here is how to run multiple trajectories simultaneously.

---

## Transition Path Sampling (TPS)

*Independent jobs*

Whether doing fixed path length or flexible path length, you can run several independent walkers for TPS.

## Transition Interface Sampling (TIS)

*Independent jobs*

In regular TIS (without replica exchange), the interfaces are completely independent, and so each interface can be run as a separate job. Since some interfaces will have shorter average path lengths, those jobs will end sooner.

## Replica Exchange Transition Interface Sampling (RETIS)

*???*

This is hard to load-balance. Different ensembles have different distributions of path lengths. Although they have well-defined average path lengths, the actual lengths can vary widely. The best approach I (DWHS) have thought of is to have each trajectory run in a separate job, and use the filesystem to communicate that we're still waiting on other jobs. The code to do this ([OneWrapper](https://github.com/dwhswenson/OneWrapper)) was an ugly hack of Python and bash, and is about 3/4 tested. OneWrapper was designed under the assumption that you have a high-demand, high-availability cluster: so if you free a node, others will use it, and you don't have to wait too long for a node to be free.

## Single Replica Transition Interface Sampling (SRTIS)

*Fixed bias: Independent jobs*

*Adaptive bias: ???*

In fixed bias SRTIS, we have independent walkers. In adaptive bias, the bias needs to be adjusted regularly. This requires careful thought on how parallelization affects detailed balance, which Peter and Weina may have already done, but I haven't.

## Adaptive Multilevel Splitting (AMS) (not supported in 1.0)

*Initial trajectories: Independent jobs*

*AMS itself: None possible?*

AMS start by getting a lot (maybe 10k?) of trajectories in what TIS would call the "innermost interface." This can be done by running an arbitrary number of trajectories from the initial state (although I'd caution against that number getting too large).

After the initial trajectories are calculated, each AMS step replaces one trajectory. I do not think this can be parallelized, beyond the parallelization of the trajectory dynamics.