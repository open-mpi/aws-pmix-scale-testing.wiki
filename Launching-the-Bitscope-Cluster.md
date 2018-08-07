There are two Pis I'll refer to. The powerPi is the Raspberry Pi (RPi) that uses the powerPi script to turn on the cluster. The krakenPi is the RPi that contains the Kraken scripts, as well as the boot images for the compute nodes.

### Booting and shutting down cluster

Plug the power cord into the back of the RPi cluster. Make sure the powerPi is connected to a monitor. Once the pi is booted up, use user pi and password raspberry to login. 


On the krakenPi, you'll need to run the kraken script. The kraken script will distribute the images and send out dhcp acknowledgements. If the krakenPi is not on, turn it on. User: pi Pass: raspberry

    cd ~/go/bin
    sudo ./kraken        //Will run script
    alt+F2               //This will open up a new shell window so that kraken can run in the background
    alt+F1               //Will take you back to the kraken window (You can have any number of these open)

Within the RPi cluster chassis, locate the three switches that connect all of the pis. There will be square lights on them. You'll need to WAIT to do anything beyond this until the lights on the switches stop blinking. 

Now, on the powerPi. In the home directory:

    cd /go/bin
    ./piPower -a -on           //Turns all compute nodes on
    ./piPower -r 1-10 -on      //Would turn on pis 1 to 10 on (Another option instead of turning them all on)

