# Class: Events

## Table of contents

### Constructors

- [constructor](../wiki/Events#constructor)

### Properties

- [CLOSED](../wiki/Events#closed)
- [ERROR](../wiki/Events#error)
- [HEARTBEAT](../wiki/Events#heartbeat)
- [OPENED](../wiki/Events#opened)
- [STARTED](../wiki/Events#started)
- [STOPPED](../wiki/Events#stopped)
- [STRIKE](../wiki/Events#strike)
- [TIMEOUT](../wiki/Events#timeout)
- [UNAUTHORIZED](../wiki/Events#unauthorized)

## Constructors

### <a id="constructor" name="constructor"></a> constructor

• **new Events**()

## Properties

### <a id="closed" name="closed"></a> CLOSED

▪ `Static` `Readonly` **CLOSED**: ``"CLOSED"``

Emitted when the websocket is closed.

#### Defined in

[events.ts:11](https://github.com/novagen/smhi-thunder/blob/975b7ec/src/events.ts#L11)

___

### <a id="error" name="error"></a> ERROR

▪ `Static` `Readonly` **ERROR**: ``"ERROR"``

Emitted if an error occurs.

#### Defined in

[events.ts:3](https://github.com/novagen/smhi-thunder/blob/975b7ec/src/events.ts#L3)

___

### <a id="heartbeat" name="heartbeat"></a> HEARTBEAT

▪ `Static` `Readonly` **HEARTBEAT**: ``"HEARTBEAT"``

Emitted when a heartbeat is received.

#### Defined in

[events.ts:7](https://github.com/novagen/smhi-thunder/blob/975b7ec/src/events.ts#L7)

___

### <a id="opened" name="opened"></a> OPENED

▪ `Static` `Readonly` **OPENED**: ``"OPENED"``

Emitted when the websocket is opened.

#### Defined in

[events.ts:9](https://github.com/novagen/smhi-thunder/blob/975b7ec/src/events.ts#L9)

___

### <a id="started" name="started"></a> STARTED

▪ `Static` `Readonly` **STARTED**: ``"STARTED"``

Emitted when the client is started.

#### Defined in

[events.ts:15](https://github.com/novagen/smhi-thunder/blob/975b7ec/src/events.ts#L15)

___

### <a id="stopped" name="stopped"></a> STOPPED

▪ `Static` `Readonly` **STOPPED**: ``"STOPPED"``

Emitted when the client is stopped.

#### Defined in

[events.ts:17](https://github.com/novagen/smhi-thunder/blob/975b7ec/src/events.ts#L17)

___

### <a id="strike" name="strike"></a> STRIKE

▪ `Static` `Readonly` **STRIKE**: ``"STRIKE"``

Emitted when a lightning strike is received.

#### Defined in

[events.ts:5](https://github.com/novagen/smhi-thunder/blob/975b7ec/src/events.ts#L5)

___

### <a id="timeout" name="timeout"></a> TIMEOUT

▪ `Static` `Readonly` **TIMEOUT**: ``"TIMEOUT"``

Emitted when a timeout occurs. The client will try to reconnect.

#### Defined in

[events.ts:19](https://github.com/novagen/smhi-thunder/blob/975b7ec/src/events.ts#L19)

___

### <a id="unauthorized" name="unauthorized"></a> UNAUTHORIZED

▪ `Static` `Readonly` **UNAUTHORIZED**: ``"UNAUTHORIZED"``

Emitted when the websocket connection was unauthorized.

#### Defined in

[events.ts:13](https://github.com/novagen/smhi-thunder/blob/975b7ec/src/events.ts#L13)
