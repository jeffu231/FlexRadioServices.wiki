# Flex Radio Services Web API
## Version: 1.0

### /api/frs/v1/configuration/version

#### GET
##### Summary:

Get the version of the application

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /api/frs/v1/configuration/catport/settings

#### GET
##### Summary:

Retrieves the CAT port settings configuration.

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /api/frs/v1/configuration/mqtt/settings

#### GET
##### Summary:

Retrieves the MQTT broker settings configuration.

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /api/frs/v1/configuration/radio/settings

#### GET
##### Summary:

Retrieves the radio settings configuration.

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /api/frs/v1/radio/radios

#### GET
##### Summary:

Get a list of all discovered radios.

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /api/frs/v1/radio/radios/{id}/connect

#### POST
##### Summary:

Connects a radio.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path | The id of the radio. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not Found |

### /api/frs/v1/radio/radios/{id}/disconnect

#### POST
##### Summary:

Disconnects a radio.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path | The id of the radio. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not Found |

### /api/frs/v1/radio/radios/{id}/clients

#### GET
##### Summary:

Get all GUI clients for a specific radio.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path | The id of the radio. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not Found |
| 503 | Service Unavailable |

### /api/frs/v1/radio/radios/{id}/slices

#### GET
##### Summary:

Get all slices for a specific radio regardless of the client.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path | The id of the radio. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not Found |
| 503 | Service Unavailable |

### /api/frs/v1/radio/radios/{id}/{clientId}/slices

#### GET
##### Summary:

Get all slices for a specific client.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path | The id of the radio. | Yes | string |
| clientId | path | The client id on the radio. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not Found |
| 503 | Service Unavailable |

### /api/frs/v1/radio/radios/{id}/{clientId}/slices/{letter}

#### GET
##### Summary:

Get a specific slice.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path | The id of the radio. | Yes | string |
| clientId | path | The client id on the radio. | Yes | string |
| letter | path | The Slice letter identifier within the client. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not Found |
| 503 | Service Unavailable |

#### PATCH
##### Summary:

Patches a slice using a JSON Patch document.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path | The radio id. | Yes | string |
| clientId | path | The client id the slice you want to patch is located on. | Yes | string |
| letter | path | The Slice letter identifier within the client. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 404 | Not Found |
| 503 | Service Unavailable |

### /api/frs/v1/radio/radios/{id}/spots

#### POST
##### Summary:

Submits a list of spots to the specified radio.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path | The unique identifier of the radio. (Not the client id) | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not Found |
| 503 | Service Unavailable |

#### DELETE
##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not Found |
| 503 | Service Unavailable |

### /api/frs/v1/radio/radios/{id}/spots/{callsign}/{frequency}

#### DELETE
##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | string |
| callsign | path |  | Yes | string |
| frequency | path |  | Yes | double |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not Found |
| 503 | Service Unavailable |
