# Class: Client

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

[client.ts:22](https://github.com/novagen/smhi-thunder/blob/362300b/src/client.ts#L22)

## Accessors

### config

• `get` **config**(): [`Config`](../wiki/Exports#config)

#### Returns

[`Config`](../wiki/Exports#config)

#### Defined in

[client.ts:33](https://github.com/novagen/smhi-thunder/blob/362300b/src/client.ts#L33)

___

### heartbeat

• `get` **heartbeat**(): `Heartbeat`

#### Returns

`Heartbeat`

#### Defined in

[client.ts:37](https://github.com/novagen/smhi-thunder/blob/362300b/src/client.ts#L37)

## Methods

### getWebSocket

▸ **getWebSocket**(): ``null`` \| `WebSocket`

Get the current websocket connection.

#### Returns

``null`` \| `WebSocket`

The current websocket connection.

#### Defined in

[client.ts:85](https://github.com/novagen/smhi-thunder/blob/362300b/src/client.ts#L85)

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

[client.ts:46](https://github.com/novagen/smhi-thunder/blob/362300b/src/client.ts#L46)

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

[client.ts:69](https://github.com/novagen/smhi-thunder/blob/362300b/src/client.ts#L69)
