In the pulse sequence mode, we have an option to do a simple frequency and amplitude ramp of the RF signal. To recap, the syntax when adding a DDS pulse is like this:
```python
DDS = [('DDS_0', start_time, duration, frequency, amplitude, phase, frequency_ramp_rate, amplitude_ramp_rate),
]
```

Now supposed we want to create a DDS pulse (with a fixed amplitude) that consists of a frequency ramp as shown in the figure below, how do we write it?

![Freq ramping](https://github.com/RikenClock/pulse_sequencer/blob/master/wiki_related/006_frequency_ramp.jpg)