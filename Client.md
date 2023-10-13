# Class: Client

Thunder Client.

## Hierarchy

- `EventEmitter`

  ↳ **`Client`**

## Table of contents

### Constructors

- [constructor](../wiki/Client#constructor)

### Accessors

- [config](../wiki/Client#config)
- [heartbeat](../wiki/Client#heartbeat)

### Methods

- [getWebSocket](../wiki/Client#getwebsocket)
- [start](../wiki/Client#start)
- [stop](../wiki/Client#stop)

## Constructors

### constructor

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

[client.ts:27](https://github.com/novagen/smhi-thunder/blob/6b92392/src/client.ts#L27)

## Accessors

### config

• `get` **config**(): [`Config`](../wiki/Exports#config)

Get configuration.

#### Returns

[`Config`](../wiki/Exports#config)

The configuration.

#### Defined in

[client.ts:42](https://github.com/novagen/smhi-thunder/blob/6b92392/src/client.ts#L42)

___

### heartbeat

• `get` **heartbeat**(): `Heartbeat`

Get heartbeat monitor.

#### Returns

`Heartbeat`

The heartbeat monitor.

#### Defined in

[client.ts:50](https://github.com/novagen/smhi-thunder/blob/6b92392/src/client.ts#L50)

## Methods

### getWebSocket

▸ **getWebSocket**(): ``null`` \| `WebSocket`

Get the current websocket connection.

#### Returns

``null`` \| `WebSocket`

The current websocket connection.

#### Defined in

[client.ts:98](https://github.com/novagen/smhi-thunder/blob/6b92392/src/client.ts#L98)

___

### start

▸ **start**(`noEmit?`): `Promise`<`void`\>

Start the client.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `noEmit` | `boolean` | `false` | If true, the client will not emit the STARTED event. |

#### Returns

`Promise`<`void`\>

#### Defined in

[client.ts:59](https://github.com/novagen/smhi-thunder/blob/6b92392/src/client.ts#L59)

___

### stop

▸ **stop**(`noEmit?`): `void`

Stop the client.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `noEmit` | `boolean` | `false` | If true, the client will not emit the STOPPED event. |

#### Returns

`void`

#### Defined in

[client.ts:82](https://github.com/novagen/smhi-thunder/blob/6b92392/src/client.ts#L82)
