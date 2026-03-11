# Overview

The service has multiple configuration options to adapt it to your needs. There are 3 main sections.

## Radio Settings

This section defines the radio identifier to connect to and whether to auto connect. The radio identifier is the same as the radio serial number. The Full Duplex Mute bug logic can be enabled or disabled.

```json
"RadioSettings":{
    "AutoConnect": true,
    "PreferredRadioIdentifier": "0000-0000-0000-0000",
    "FullDuplexMuteLogicEnabled": true
  }
```

## MQTT Settings

This section provides the settings to connect to an MQTT Broker for publishing messages.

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

## Cat Ports

The service allows you to configure many different CAT ports to provide radio information. This supports multiple clients on the same radio. The sample below defines a port listening on 6005 for the specified client on the radio that tracks the transmit slice. It will provide CAT frequency data that follows the transmit slice. So if your logging software only supports one radio, you can have it follow the transmit slice info so you are always logging to the last transmit information. 

The next section defines a port 6006 that only tracks the designated Slice of letter A. 

```json
"CatPorts": {
    "PortSettings": [
      {
        "PortFriendlyName": "SmartSDR-Mac Transmit",
        "ClientId": "A1B4C604-09E0-483D-A2FB-2D18A8270268",
        "Protocol": "TCP",
        "PortNumber": 6005,
        "PortSliceType": "Transmit",
        "VfoASliceLetter": "",
        "VfoBSliceLetter": "",
        "AutoSwitchTxSlice": true
      },
      {
        "PortFriendlyName": "SmartSDR-Mac Slice A",
        "ClientId": "A1B4C604-09E0-483D-A2FB-2D18A8270268",
        "Protocol": "TCP",
        "PortNumber": 6006,
        "PortSliceType": "Designated",
        "VfoASliceLetter": "A",
        "VfoBSliceLetter": "",
        "AutoSwitchTxSlice": true
      }
   ]
}
```

You can find a full example here: [Config example](https://raw.githubusercontent.com/jeffu231/FlexRadioServices/refs/heads/master/FlexRadioServices/Example/appsettings.user.json)
