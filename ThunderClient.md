# Class: ThunderClient

## Hierarchy

- `EventEmitter`

  ↳ **`ThunderClient`**

## Table of contents

### Constructors

- [constructor](../wiki/ThunderClient#constructor)

### Properties

- [CLOSED](../wiki/ThunderClient#closed)
- [ERROR](../wiki/ThunderClient#error)
- [HEARTBEAT](../wiki/ThunderClient#heartbeat)
- [OPENED](../wiki/ThunderClient#opened)
- [STARTED](../wiki/ThunderClient#started)
- [STOPPED](../wiki/ThunderClient#stopped)
- [STRIKE](../wiki/ThunderClient#strike)
- [TIMEOUT](../wiki/ThunderClient#timeout)
- [UNAUTHORIZED](../wiki/ThunderClient#unauthorized)

### Methods

- [getClient](../wiki/ThunderClient#getclient)
- [start](../wiki/ThunderClient#start)
- [stop](../wiki/ThunderClient#stop)

## Constructors

### <a id="constructor" name="constructor"></a> constructor

• **new ThunderClient**(`username?`, `password?`)

Create a new ThunderClient.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `username` | `undefined` \| `string` | `undefined` | The username to use for authentication. If not provied the SMHI_USERNAME environment variable will be used. |
| `password` | `undefined` \| `string` | `undefined` | The password to use for authentication. If not provied the SMHI_PASSWORD environment variable will be used. |

#### Overrides

EventEmitter.constructor

#### Defined in

[thunderClient.ts:40](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L40)

## Properties

### <a id="closed" name="closed"></a> CLOSED

▪ `Static` `Readonly` **CLOSED**: ``"CLOSED"``

Emitted when the websocket is closed.

#### Defined in

[thunderClient.ts:16](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L16)

___

### <a id="error" name="error"></a> ERROR

▪ `Static` `Readonly` **ERROR**: ``"ERROR"``

Emitted if an error occurs.

#### Defined in

[thunderClient.ts:8](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L8)

___

### <a id="heartbeat" name="heartbeat"></a> HEARTBEAT

▪ `Static` `Readonly` **HEARTBEAT**: ``"HEARTBEAT"``

Emitted when a heartbeat is received.

#### Defined in

[thunderClient.ts:12](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L12)

___

### <a id="opened" name="opened"></a> OPENED

▪ `Static` `Readonly` **OPENED**: ``"OPENED"``

Emitted when the websocket is opened.

#### Defined in

[thunderClient.ts:14](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L14)

___

### <a id="started" name="started"></a> STARTED

▪ `Static` `Readonly` **STARTED**: ``"STARTED"``

Emitted when the client is started.

#### Defined in

[thunderClient.ts:20](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L20)

___

### <a id="stopped" name="stopped"></a> STOPPED

▪ `Static` `Readonly` **STOPPED**: ``"STOPPED"``

Emitted when the client is stopped.

#### Defined in

[thunderClient.ts:22](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L22)

___

### <a id="strike" name="strike"></a> STRIKE

▪ `Static` `Readonly` **STRIKE**: ``"STRIKE"``

Emitted when a lightning strike is received.

#### Defined in

[thunderClient.ts:10](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L10)

___

### <a id="timeout" name="timeout"></a> TIMEOUT

▪ `Static` `Readonly` **TIMEOUT**: ``"TIMEOUT"``

Emitted when a timeout occurs. The client will try to reconnect.

#### Defined in

[thunderClient.ts:24](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L24)

___

### <a id="unauthorized" name="unauthorized"></a> UNAUTHORIZED

▪ `Static` `Readonly` **UNAUTHORIZED**: ``"UNAUTHORIZED"``

Emitted when the websocket connection was unauthorized.

#### Defined in

[thunderClient.ts:18](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L18)

## Methods

### <a id="getclient" name="getclient"></a> getClient

▸ **getClient**(): ``null`` \| `WebSocket`

Get the current websocket connection.

#### Returns

``null`` \| `WebSocket`

The current websocket connection.

#### Defined in

[thunderClient.ts:90](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L90)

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

[thunderClient.ts:51](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L51)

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

[thunderClient.ts:74](https://github.com/novagen/thunder/blob/c22951b/src/thunderClient.ts#L74)
