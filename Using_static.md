In this page, we describe steps that will get the Pulser up and running in a simple fixed frequency mode.

### Setting up the LabRAD manager and Pulser server

1) Assumed that all the software is installed and you have cloned the code from the repository, go ahead and open LadRAD manager. You should see the LabRAD window like the one below. You can leave the port as it is. Put in the password if you need (you can change it later).

![LabRAD initial](https://github.com/RikenClock/pulse_sequencer/blob/master/wiki_related/002_initial_LabRAD.tiff)

2) Now after this simply click the top left "Play" button. This will start the Manager server and the Registry server. 

![LabRAD blank](https://github.com/RikenClock/pulse_sequencer/blob/master/wiki_related/001_blank_LabRAD.tiff)

3) Then those two servers should appear.

![LabRAD basic server](https://github.com/RikenClock/pulse_sequencer/blob/master/wiki_related/003_basic_server_LabRAD.tiff)

4) Navigate in the command prompt to "Python_files" -> "servers" -> "pulser". Then run the server script by typing `python pulser_ok.py`

5) If there's nothing wrong, the Pulser server should appear in the LabRAD manager.

### Using the server by a client connection

So now that the server is running, to make the server change the frequency or amplitude of one of the DDS channel, we need to use a "client" to talk to the server.

1) Open a python console.

2) `import labrad` then `cxn = labrad.connect()`. This will connect to the local LabRAD manager. Enter the password is it's needed.

3) Now type `cxn`. This will list all available servers. You should see the server called pulser in it.

4) Do `pulser = cxn.pulser` then type `pulser` and this will list all available commands that you can use.

5) To change the frequency/amplitude of the DDS channel, we need to know the channel name. This is listed in the file called `hardwareConfiguration.py` in the same "pulser" folder.
