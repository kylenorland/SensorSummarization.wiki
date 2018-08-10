Welcome to the SensorSummarization wiki!

Location of the code is Sensoria server:

```
/home/cannonball/SensorSummarization/SensorSummarization
```

Use the cannonball account to execute this code. Use the following commands first before running the python script:

```
module load python/2.7.11
```
This version is only supported in the CentOS version installed in the server.

Execute the following file:
```
python searchNetwork.py
```
The location of the image directory is mentioned in the ``fullCameraCheckVer2.py`` file. In this file, check the variables ``baseImage``, ``filePath``, ``searchString`` and ``searchString2`` before deploying it.  ``searchNetwork.py`` file is internally using this file.
