# Flex Radio Services

A utility API for integrating with Flex 6xxx radios. May work with 8xxx series, but has not been tested.

## REST API

Provides many restful api endpoints to get the state of the radio like connected clients, overall slices, client slices as well as to be able to push spots to the radio. 

[REST API](REST-API)

See the swagger for additional details. myhost.com/api/frs/swagger/index.html

## CAT

Simple CAT functions to support WSJT and simple loggers to get / set frequency mode information and command the radio into and out of TX. It supports the Kenwood and Flex commands. It should mostly work with anything like SmartCAT does. CAT TCP ports are configurable and can follow any slice along with the transmit or active slice. The number of exposed ports with slice / client configuration is very flexible. This closely mirrors the functionality of SmartCAT without the need for a windows ui or machine.

## MQTT

Provides for a MQTT broker connection to publish some of the core state changes that occur in the radio.

[MQTT Overview](MQTT)


## Full Duplex Mute issue

This voodoo is to work around an issue in the Flex when Full duplex is on, the transmitting slice is not muted. If you have split paths on that slice for a transverter, you will hear own audio delayed when in full duplex. Full duplex should always mute the audio that occurs on the transmit slice. So the logic checks if Full Duplex is on and the transmitting slice has a different RxAnt and TxAnt, then it mutes the slice on Tx if not muted and restores the state on Rx. This workaround can be enabled or disabled in the configuration.

Use case. 

Flex 6600 connected to a transverter using the split tranvserter ports and using RX_A for the receive path and XVTA for the transmit path. You want to be able to listen on 6M while the radio is transmitting on 2M via the transverter. So you put the radio in full duplex, so that the 6M is not muted when transmitting on 2M. However when you transmit on 2M, the audio from your own signal is not muted because it is being heard on the Rx path.

## Configuration

The appsettings.user.json in the source tree is a working example of the user settings to establish working CAT ports and MQTT configuration. This file needs to be located in /app/appsettings/appsettings.user.json in the container. The compose file has a volume created in that location to store the file so it can persist and be updated without modifying the source tree.

## Deployment

The application is designed to be deployed in a Docker container.





