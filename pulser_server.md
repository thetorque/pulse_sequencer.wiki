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

#### Running the server
There are multiple ways of running LabRAD server. The easiest is to run this python script itself. At the end of this script, you will see

```python
if __name__ == "__main__":
    from labrad import util
    util.runServer( Pulser() )
```

So if you run this script in the command_line like `python pulser_ok.py` it will run this chunk of code.