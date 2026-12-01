# UgXpUps
Xpenology on DXP2800 utilising US2000 UPS

I could not find any documentation on setting up the UGREEN US2000 UPS within DSM when running Xpenology on a UGREEN DXP2800. DSM does not support the USB input signal from the US2000 UPS therefore a docker container is used instead.

This assumes you know how to use containers within DSM.

Create a docker folder and put the ups.conf file in to it and mount it on the docker container (see yaml for example) so the docker image can utilise it.

Create a new project in container manager and use the text within the .yaml file.

Once the container is up go into DSM control panel, Hardware and power, UPS:
Enable UPS support
Select 'Synology UPS Server' as the UPS type
Set the 'Time before Synolgy Nas enters standby mode' to 5 minutes (the UPS should normally last about 10 mins so this should give you enough time for a safe shut down)
Set the 'UPS server IP' to the container IP (172.30.1.2 if the yaml config is used)

You should now be able to see the device info (ignore the 65500 time as it won't last that long).
