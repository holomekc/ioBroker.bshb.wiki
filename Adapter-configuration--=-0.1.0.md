![configuration](https://github.com/holomekc/ioBroker.bshb/blob/master/wiki/images/configuration.PNG)

**Bosch Smart Home Controller IP address:**

In this field you need to enter the local IPv4 address of the Bosch Smart Home Controller (BSHC). You can find this address in your router network information or in the Bosch Smart Home App: Settings -> System -> Smart Home Controller.

**Bosch Smart Home Controller Mac address:**

In this field you need to enter the mac address of the BSHC. You can find this address in your router network information or in the Bosch Smart Home App: Settings -> System -> Smart Home Controller.

**Unique identifier of created client:**

In this field you need to enter a unique identifier. This identifier is used for client certificate creation and helps the application to pick the correct certificate after creation. The application automatically add the prefix "oss_ioBroker.bshb_" so do not enter this information. A unique uuidv4 is a good choice: [uuid generator](https://www.uuidgenerator.net/version4)

**Bosch Controller password:**

Here you need to enter the system password which you have configured for your BSHC. This password is only used during pairing process so you can remove it after the pairing was successful. As mentioned the password is only used for pairing and is not transmitted anywhere else.

**Client certificate directory:**

This is the absolute path to a directory where the adapter can store and read client certificates which are needed for communication with BSHC. make sure that the directory exists and that the iobroker user is able to access the directory. E.g.:
`cd /home/iobroker
mkdir certs
sudo chown iobroker:iobroker certs
sudo chmod 744 certs`

**Delay during pairing attempts in ms:**

When you start the adapter it first tests if the communication with BSHC is possible if not it starts the pairing process. For the paring process the adapter sends a request to BSHC. The BSHC needs to be in pairing mode (press button for some time). This delay only defines the time the adapter waits until it tries again to pair in case the previous atempt was not successful