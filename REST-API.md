# Flex Radio Services Web API

## Overview

| | |
|---|---|
| **Version** | 1.0 |
| **OpenAPI** | 3.0.4 |

## Endpoints

### GET `/api/frs/v1/configuration/version`

**Get the version of the application**

**Tags:** `Configuration`

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |

---

### GET `/api/frs/v1/configuration/catport/settings`

**Retrieves the CAT port settings configuration.**

**Tags:** `Configuration`

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |

---

### GET `/api/frs/v1/configuration/mqtt/settings`

**Retrieves the MQTT broker settings configuration.**

**Tags:** `Configuration`

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |

---

### GET `/api/frs/v1/configuration/radio/settings`

**Retrieves the radio settings configuration.**

**Tags:** `Configuration`

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |

---

### GET `/api/frs/v1/radio/radios`

**Get a list of all discovered radios.**

**Tags:** `Radio`

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |

---

### POST `/api/frs/v1/radio/radios/{id}/connect`

**Connects a radio.**

**Tags:** `Radio`

**Parameters**

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `id` | path | `string` | ✓ | The id of the radio. |

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |
| `404` | Not Found |

---

### POST `/api/frs/v1/radio/radios/{id}/disconnect`

**Disconnects a radio.**

**Tags:** `Radio`

**Parameters**

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `id` | path | `string` | ✓ | The id of the radio. |

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |
| `404` | Not Found |

---

### GET `/api/frs/v1/radio/radios/{id}/clients`

**Get all GUI clients for a specific radio.**

**Tags:** `Radio`

**Parameters**

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `id` | path | `string` | ✓ | The id of the radio. |

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |
| `404` | Not Found |
| `503` | Service Unavailable |

---

### GET `/api/frs/v1/radio/radios/{id}/slices`

**Get all slices for a specific radio regardless of the client.**

**Tags:** `Radio`

**Parameters**

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `id` | path | `string` | ✓ | The id of the radio. |

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |
| `404` | Not Found |
| `503` | Service Unavailable |

---

### GET `/api/frs/v1/radio/radios/{id}/{clientId}/slices`

**Get all slices for a specific client.**

**Tags:** `Radio`

**Parameters**

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `id` | path | `string` | ✓ | The id of the radio. |
| `clientId` | path | `string` | ✓ | The client id on the radio. |

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |
| `404` | Not Found |
| `503` | Service Unavailable |

---

### GET `/api/frs/v1/radio/radios/{id}/{clientId}/slices/{letter}`

**Get a specific slice.**

**Tags:** `Radio`

**Parameters**

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `id` | path | `string` | ✓ | The id of the radio. |
| `clientId` | path | `string` | ✓ | The client id on the radio. |
| `letter` | path | `string` | ✓ | The Slice letter identifier within the client. |

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |
| `404` | Not Found |
| `503` | Service Unavailable |

---

### PATCH `/api/frs/v1/radio/radios/{id}/{clientId}/slices/{letter}`

**Patches a slice using a JSON Patch document.**

**Tags:** `Radio`

**Parameters**

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `id` | path | `string` | ✓ | The radio id. |
| `clientId` | path | `string` | ✓ | The client id the slice you want to patch is located on. |
| `letter` | path | `string` | ✓ | The Slice letter identifier within the client. |

**Request Body**

JSON Patch document

Content-Type: `application/json-patch+json`

Array of *See [Operation](#schemas)*

Content-Type: `application/json`

Array of *See [Operation](#schemas)*

Content-Type: `text/json`

Array of *See [Operation](#schemas)*

Content-Type: `application/*+json`

Array of *See [Operation](#schemas)*

**Responses**

| Code | Description |
|------|-------------|
| `404` | Not Found |
| `503` | Service Unavailable |

---

### POST `/api/frs/v1/radio/radios/{id}/spots`

**Submits a list of spots to the specified radio.**

**Tags:** `Radio`

**Parameters**

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `id` | path | `string` | ✓ | The unique identifier of the radio. (Not the client id) |

**Request Body**

A List of type <see cref="T:FlexRadioServices.Models.Spot">Spot</see> to be submitted.

Content-Type: `application/json-patch+json`

Array of *See [Spot](#schemas)*

Content-Type: `application/json`

Array of *See [Spot](#schemas)*

Content-Type: `text/json`

Array of *See [Spot](#schemas)*

Content-Type: `application/*+json`

Array of *See [Spot](#schemas)*

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |
| `404` | Not Found |
| `503` | Service Unavailable |

---

### DELETE `/api/frs/v1/radio/radios/{id}/spots`

**Tags:** `Radio`

**Parameters**

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `id` | path | `string` | ✓ |  |

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |
| `404` | Not Found |
| `503` | Service Unavailable |

---

### DELETE `/api/frs/v1/radio/radios/{id}/spots/{callsign}/{frequency}`

**Tags:** `Radio`

**Parameters**

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `id` | path | `string` | ✓ |  |
| `callsign` | path | `string` | ✓ |  |
| `frequency` | path | `number` | ✓ |  |

**Responses**

| Code | Description |
|------|-------------|
| `200` | OK |
| `404` | Not Found |
| `503` | Service Unavailable |

---

## Schemas

### AGCMode

`integer`

### CatPortSettings

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `portSettings` | array of *See [PortSettings](#schemas)* |  |  |

### MqttBrokerSettings

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `brokerHost` | `string` |  |  |
| `brokerPort` | `integer` |  |  |
| `clientId` | `string` |  |  |
| `clientUser` | `string` |  |  |
| `clientPassword` | `string` |  |  |
| `rootTopic` | `string` |  |  |

### Operation

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `operationType` | [OperationType](#schemas) |  |  |
| `path` | `string` |  |  |
| `op` | `string` |  |  |
| `from` | `string` |  |  |
| `value` | `any` |  |  |

### OperationType

`integer`

### PortSettings

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `portFriendlyName` | `string` |  |  |
| `protocol` | `string` |  |  |
| `portNumber` | `integer` |  |  |
| `portSliceType` | [PortSliceType](#schemas) |  |  |
| `clientId` | `string` |  |  |
| `vfoASliceLetter` | `string` |  |  |
| `vfoBSliceLetter` | `string` |  |  |
| `autoSwitchTxSlice` | `boolean` |  |  |

### PortSliceType

`integer`

### ProblemDetails

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `string` |  |  |
| `title` | `string` |  |  |
| `status` | `integer` |  |  |
| `detail` | `string` |  |  |
| `instance` | `string` |  |  |

### RadioClientProxy

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `clientId` | `string` |  |  |
| `clientHandle` | `integer` |  |  |
| `station` | `string` |  |  |
| `programName` | `string` |  |  |
| `isLocalPtt` | `boolean` |  |  |
| `transmitSliceLetter` | `string` |  |  |

### RadioProxy

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ip` | `string` |  | The TCP IP address of the radio |
| `branchName` | `string` |  | "dev", "Beta", "Alpha", blank for master.
Populated during build of Flexlib |
| `model` | `string` |  | The model name of the radio, i.e. "FLEX-6500" or "FLEX-6700" |
| `nickname` | `string` |  | The Nickname string stored in the radio |
| `callsign` | `string` |  | The Callsign string stored in the radio |
| `serial` | `string` |  | The serial number of the radio, including dashes |
| `version` | `string` |  |  |
| `connected` | `boolean` |  | The status of the connection.  True when the radio
is connected, false when the radio is disconnected |
| `connectedState` | `string` |  | The state of the radio connection, i.e. "Update", "Updating", "Available", "In Use" |
| `status` | `string` |  |  |
| `commandPort` | `integer` |  |  |
| `isWan` | `boolean` |  |  |
| `boundClientId` | `string` |  |  |
| `clientHandle` | `integer` |  |  |
| `guiClientId` | `string` |  |  |
| `guiClients` | array of *See [RadioClientProxy](#schemas)* |  |  |
| `transmitSlice` | `string` |  |  |
| `txClientHandle` | `integer` |  | The ClientHandle of the client that is transmitting. This value
is set to 0 when there are no transmitting clients. |

### RadioSettings

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `autoConnect` | `boolean` |  |  |
| `preferredRadioIdentifier` | `string` |  |  |

### SliceProxy

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `clientHandle` | `integer` |  | Client handle of the GUI client that owns the Slice. |
| `owner` | `string` |  |  |
| `isTransmitSlice` | `boolean` |  | Gets or sets whether the Slice is the transmit slice on the GUI client. |
| `active` | `boolean` |  | Gets or sets whether the Slice is the Active Slice. |
| `index` | `integer` |  | Gets the slice index of the Slice. |
| `letter` | `string` |  |  |
| `freq` | `number` |  |  |
| `step` | `integer` |  |  |
| `mode` | `string` |  | Gets or sets the demodulation mode for the slice as a string: 
"USB", "DIGU", "LSB", "DIGL", "CW", "DSB", "AM", "SAM", "FM" |
| `nrOn` | `boolean` |  |  |
| `nbOn` | `boolean` |  |  |
| `wnbOn` | `boolean` |  |  |
| `anfOn` | `boolean` |  |  |
| `apfOn` | `boolean` |  |  |
| `nrLevel` | `integer` |  |  |
| `nbLevel` | `integer` |  |  |
| `wnbLevel` | `integer` |  |  |
| `anfLevel` | `integer` |  |  |
| `apfLevel` | `integer` |  |  |
| `mute` | `boolean` |  |  |
| `audioGain` | `integer` |  |  |
| `audioPan` | `integer` |  | Gets or sets the left-right pan for the Slice audio from 0 to 100.  
A value of 50 pans evenly between left and right. |
| `agcMode` | [AGCMode](#schemas) |  |  |
| `agcOffLevel` | `integer` |  |  |
| `agcThreshold` | `integer` |  |  |
| `diversityOn` | `boolean` |  |  |
| `lock` | `boolean` |  | Gets or sets whether the Slice is locked.  When locked, 
the Slice frequency cannot be changed. |
| `recordOn` | `boolean` |  |  |
| `playOn` | `boolean` |  |  |
| `xitOn` | `boolean` |  |  |
| `ritOn` | `boolean` |  |  |
| `xitFreq` | `integer` |  |  |
| `ritfreq` | `integer` |  |  |
| `filterWidth` | `string` |  |  |
| `filterHigh` | `integer` |  |  |
| `filterLow` | `integer` |  |  |
| `rfGain` | `integer` |  | Gets Sets the RFGain on the Panadapter this Slice is attached to. |
| `rxAnt` | `string` |  |  |
| `txAnt` | `string` |  | Gets or sets the transmit antenna for the slice as a string:
"ANT1", "ANT2", "XVTR" |
| `pan` | `number` |  | Gets or sets the bandwidth for the Panadapter this slice is attached to. |
| `band` | `string` |  |  |
| `xvtr` | `string` |  | Xvtr setting for the Panadapter this slice is attached to. |
| `daxChannel` | `integer` |  | Gets or sets the DAX Channel for the Slice, from 0 to 8 |

### Spot

Represents a single DX Spot as provided by telnet, N1MM, or other Client

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `rxFrequency` | `number` |  | The frequency to be used to place the Spot.  If no TXFrequency is set, this is the assumed TX Frequency (simplex). |
| `txFrequency` | `number` |  | (optional) This field would indicate a Split spot with a different 
transmit frequency than the RX frequency.  When this field is
blank, it is assumed to be a simplex Spot where the TX Frequency
matches the RX Frequency.  Note that triggering a Spot with this
field set does not automatically create a Split Slice as of v2.3.x. |
| `mode` | `string` |  | The Mode specified for the Spot.  Note that this may not always be provided
and may not map directly to a DSPMode (e.g. SSB, PSK31, etc) |
| `callsign` | `string` |  | The Callsign to display for the Spot (dxcall in N1MM spot packet) |
| `color` | `string` |  | (Optional). A color represented by hex.  Typical format #AARRGGBB |
| `backgroundColor` | `string` |  | (Optional). A color represented by hex.  Typical format #AARRGGBB |
| `source` | `string` |  | A string used to identify from where the Spot came.  For example, the source
will be N1MM-[StationName] for spots that originate from N1MMSpot Ports. |
| `spotterCallsign` | `string` |  | The callsign of the spotter as is often reported on telnet. |
| `timestamp` | `string` |  | The timestamp (UTC) of the spot as reported by the original source |
| `lifetimeSeconds` | `integer` |  | An expiration time.  After this many seconds, the Spot will automatically be
removed from the radio.  Setting this property will reset the countdown timer.
Warning: Because duplicate values are allowed to "reset" this timer, care should
be taken in the client not to create a loop where an upstream PropertyChanged
event triggers a downstream Property set call (which calls the radio, which
generates a status message, which creates another PropertyChanged event...). |
| `comment` | `string` |  | The Spot comment as provided by the original Spot source. |
| `priority` | `integer` |  | The integer (1:higher-5:lower) priority of the Spot perhaps due to multipliers, etc.  Higher
priority Spots will be shown lower on the Panadapter. |
| `triggerAction` | `string` |  | The action for the radio to take when a Spot is triggered (clicked in SmartSDR).
The supported actions today are "tune" and "none".  The assumption is that a
client that sets a Spot to "none" will likely be implementing their own
functionality that tuning might interfere with. |