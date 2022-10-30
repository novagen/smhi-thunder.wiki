# Class: Client

## Hierarchy

- `EventEmitter`

  ↳ **`Client`**

## Table of contents

### Constructors

- [constructor](../wiki/Client#constructor)

### Methods

- [getWebSocket](../wiki/Client#getwebsocket)
- [start](../wiki/Client#start)
- [stop](../wiki/Client#stop)

## Constructors

### <a id="constructor" name="constructor"></a> constructor

• **new Client**(`username?`, `password?`)

Create a new ThunderClient.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `username` | `undefined` \| `string` | `undefined` | The username to use for authentication. If not provied the SMHI_USERNAME environment variable will be used. |
| `password` | `undefined` \| `string` | `undefined` | The password to use for authentication. If not provied the SMHI_PASSWORD environment variable will be used. |

#### Overrides

EventEmitter.constructor

#### Defined in

[client.ts:22](https://github.com/novagen/smhi-thunder/blob/3361621/src/client.ts#L22)

## Methods

### <a id="getwebsocket" name="getwebsocket"></a> getWebSocket

▸ **getWebSocket**(): ``null`` \| `WebSocket`

Get the current websocket connection.

#### Returns

``null`` \| `WebSocket`

The current websocket connection.

#### Defined in

[client.ts:77](https://github.com/novagen/smhi-thunder/blob/3361621/src/client.ts#L77)

___

### <a id="start" name="start"></a> start

▸ **start**(`noEmit?`): `Promise`<`void`\>

Start the client.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `noEmit` | `boolean` | `false` | If true, the client will not emit the STARTED event. |

#### Returns

`Promise`<`void`\>

#### Defined in

[client.ts:38](https://github.com/novagen/smhi-thunder/blob/3361621/src/client.ts#L38)

___

### <a id="stop" name="stop"></a> stop

▸ **stop**(`noEmit?`): `void`

Stop the client.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `noEmit` | `boolean` | `false` | If true, the client will not emit the STOPPED event. |

#### Returns

`void`

#### Defined in

[client.ts:61](https://github.com/novagen/smhi-thunder/blob/3361621/src/client.ts#L61)
