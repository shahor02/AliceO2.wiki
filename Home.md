Dear all,

Here is a tentative proposal on creating the TF CTP time-stamp needed for CCDB queries. Hopefully it covers all our use cases, which are the following types of DPL processing.

The underlying calculation is (1):

````
uint64_t getTFTimeStamp(uint64_t orbit_reset_time, short nOrbitsPerTF, uint32_t firstTFOrbit)
{
  return orbit_reset_time + nOrbitsPerTF*firstTFOrbit*OrbitPeriod;
}
````

so the question is how to extract these orbit_reset_time, `nOrbitsPerTF` and `firstTFOrbit` in different use-cases.

In the real life the CTP periodically reset the orbit number to 0 (normally at the beginning of the stable beam or when this is needed. It is guaranteed that the orbit will never wrap to 0 during the run).
At every reset it will write a CCDB object with CTP-server time of reset, with object validity from this time to at least 4 days. Also, I assume that before the actual SOR we can write to CCDB a GRP object with essential parameters including the `nOrbitsPerTF` (others are runNumber, declared detectors, readout modes, bunch-filling schema, mag.field etc.).

For most of the use cases I propose to have simple "time-stamp-sender" DPL device which calculates the timestamp and sends a message e.g. `***/TFTIMESTAMP/0` to which all other devices can subscribe (I assume the subscription to this input can be done internally by the DataProcessingDevice, with the option to avoid it if requested by the user code. Particularly, this time-stamp-sender as well as other devices which generate the time-stamp themselves, e.g. CTFreader or AODreader, should not subscribe to this message).

Below are (hopefully) all use-cases.

### A) sync. with input from FLP/DD
time-stamp-sender subscribes to `FLP/DISTSUBTIMEFRAME/0` message and at very 1st TF uses time `now` to query from CCDB the GRP and CTP-reset objects to extract the `orbit_reset_time` and `nOrbitsPerTF` (done only once). Before I was proposing to use `DataProcessingHeader.startTime`, but in the sync.proc. both are guaranteed to be within the validity range of this objects on CCDB.

The firstTFOrbit comes from the DISTSUBTIMEFRAME DataHeader.firstTForbit for every TF.
The alternative to accessing the CCDB in the very beginning (on FLP it might be time-crtitical) is to get the orbit_reset_time and nOrbitsPerTF as parameters from the ECS (as CL options?)

B) replay of real raw data with readout/DD
C) replay of emulated raw data with readout/DD
D) replay of raw data with raw-reader-workflow
E) processing of MC data from ditits/clusters
F) Async. (from CTF)
G) all other workflows, including the MC digitization
H) a special use-case is o2-sim (which is not really a workflow, but still needs access to CCDB), which in general need to be anchored to some run/TFid



will write a CCDB object ever time it resets
Since it is related to the way we are are going to do anchored MC, I start with this use-case.

1) o2-sim anchoring.
Here I guess we will provide to o2-sim either the options `--runNumber <N> --tfID <tf_orbit>` or `--timestamp


The underlying calculation is (1):

uint64_t getTFTimeStamp(uint64_t orbit_reset_time, short nOrbitsPerTF, uint32_t firstTFOrbit) { return orbit_reset_time + nOrbitsPerTF*firstTFOrbit*OrbitPeriod; }


FLP/DISTSUBTIMEFRAME/0


--
o2-sim