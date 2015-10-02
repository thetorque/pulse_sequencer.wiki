Once you have used the Pulser/DDS for some time, you might want to dig into the code behind it. This page will attempt to explain the python code such that's it's possible to apply any modification to the code.

The code is basically written by Mike Ramm when we were graduate students at UC Berkeley. I, on the other hand, am not an expert in python code. So there might be some mistake. If you find one, please contact me and I will correct it.

### Pulser server structure

The full code is in the repository. So I will not repost it here. I will instead try to explain a few important part of code.

#### Header of LabRAD server
```python
'''
### BEGIN NODE INFO
[info]
name = Pulser
version = 1.2
description =
instancename = Pulser

[startup]
cmdline = %PYTHON% %FILE%
timeout = 20

[shutdown]
message = 987654321
timeout = 20
### END NODE INFO
'''
```
This header section is to decide which name of the server to display on the LabRAD manager.

#### LabRAD server class
```python
class Pulser(LabradServer, DDS, LineTrigger):
```

A LabRAD server should inherit from the `LabradServer` class. In our case, we also inherit from `DDS` class (which also inherits from `LabradServer` class). We do this because the actual pulser hardware is doing many things like TTL switching, PMT counting, DDS pulser generator. The class `DDS` contains all the methods that's related to DDS frequency/amplitude programming. There's also a package `api` what contains FPGA board programming which we imported in this server.

#### What is LineTrigger?

LineTrigger is a functionality of the Pulser to start a pulse sequence conditioned on the state of one of its TTL input. This is useful in many scenarios.

First example is synchronisation to the 50/60 Hz AC power line. In an experiment where there are many electronic equipment nearby, there is magnetic field noise generated from current running in the power line in the lab. And of course depending on the phase of the 50/60 Hz, you might get different value of magnetic field. So if we run an experiment (pulse sequence) always at the same phase of the 50/60 Hz noise, then we decouple this noise from other noise in the lab.

Second example is synchronisation between multiple clocks. When we want to measure a frequency ration between two clocks, it is better to probe both clocks at the same time to establish common noise rejection of the clock laser. So one experiment can trigger another experiment. In this way, the timing between multiple experiments is completely under control.

#### Running the server
There are multiple ways of running LabRAD server. The easiest is to run this python script itself. At the end of this script, you will see

```python
if __name__ == "__main__":
    from labrad import util
    util.runServer( Pulser() )
```

So if you run this script in the command_line like `python pulser_ok.py` it will run this chunk of code.

#### Hardware Configuration file

There are many settings that can be changed depending on the DDS system. For example, different Pulser at different labs might have different reference frequency. At RIKEN we use 2 GHz, but at UCLA it might be 1 GHz. It's convenient to have one universal file that contains all the relevant setting.

I would like to hi-light a few useful settings in the `hardwareConfiguration.py` file.

```python
self.boardfreqrange = args.get('boardfreqrange', (0.0, 2000.0))
```
This line contains the reference frequency of the DDS board. In this case, it's 2000 MHz. DDS channel acts as a frequency scaler. So if you change your reference frequency to, for example, 1.5 GHz, you have to change this line to `(0.0, 1500.0)`.

```python
self.boardamplrange = args.get('boardamplrange', (-48.0, 6.0))
```
This is the range of the amplitude output of the DDS board (in dBm). Note that each DDS board will not output exactly the same amplitude even if you tell them to do so. This is because electronic components are a bit different. But they are roughly the same. Note that this is not the soft-limit of your DDS but the actual full range of amplitude your DDS can output.

```python
'sMOT_PROBE':channelConfiguration(1, False, False, False, False),
```
This is a configuration for output TTL channel. First string is the name of the channel `sMOT_PROBE`. Next number is the physics channel address. Next four booleans are `ismanual, manualstate,  manualinversion, autoinversion`.

`ismanual` boolean sets if this channel will be a TTL channel that we control manually by default. This is for TTL channel that's not part of the pulse sequence.

`manualstate` boolean sets the default state of the TTL channel.

`manualinversion` boolean sets whether we apply a NOT gate to this channel or not.

`autoinversion` boolean sets whether we apply a NOT gate to this channel when it's configured to be `auto`.


```python
'DDS_0':ddsConfiguration(    0,  (0.0,800.0),   (-48.0,6.0),  70.0,   -48.0),
```

The syntax is `(address, allowedfreqrange, allowedamplrange, frequency, amplitude)`, where `frequency` is the default frequency of the channel once the Pulser is powered on and `amplitude` is the default amplitude.

#### After changing anything in hardwareConfiguration.py you have to restart the Pulser server!!