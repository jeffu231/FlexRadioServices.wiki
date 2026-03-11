# MQTT Overview

The service publishes some limited data to an MQTT broker for consumption by other clients. This can be useful to create automations in something like Home Assistant or other flows like Node-Red

## Topics

### Radio Level

* {root topic}/radios/{Radio Serial}/meters   - Radio metering information  
Ex. hamradio/flexradio/radios/0000-0000-6600-0123/meters/pa_temp 26.1875
* {root topic}/radios/{Radio Serial}/mox   - Radio transmit state  
Ex. hamradio/flexradio/radios/0000-0000-6600-0123/mox
* {root topic}/radios/{Radio Serial}/tx_info  - Radio transmit slice information when transmitting
Ex. hamradio/flexradio/radios/0000-0000-6600-0123/tx_info {"slice":"B","freq":28.458,"txAnt":"ANT1"}


### Slice Level
* {root topic}/radios/{Radio Serial}/{Client Id}/slice/{Letter}/{Slice Property}  
Ex. hamradio/flexradio/radios/0000-0000-6600-0123/slice/B/freq 222.174
*  {root topic}/radios/{Radio Serial}/{Client Id}/slice/{Letter}/tx_info  - Per client transmit slice information  
Ex. hamradio/flexradio/radios/0000-0000-6600-0123/tx_info {"slice":"B","freq":28.458,"txAnt":"ANT1"}


## Configuration

MQTT is configured in the appsettings.user.json file. An example is provided below. Fill in the relevant properties with the values for your environment.

```json
"MqttBrokerSettings": {
    "BrokerHost": "mqtt.server.org",
    "BrokerPort": 1883,
    "ClientId": "Flex Radio Services",
    "ClientUser": "",
    "ClientPassword": "",
    "RootTopic": "my/root/topic"
  }
```