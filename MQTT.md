# MQTT Overview

The service publishes some limited data to an MQTT broker for consumption by other clients. This can be useful to create automations in something like Home Assistant or other flows like Node-Red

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