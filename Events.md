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

### constructor

• **new Events**()

## Properties

### CLOSED

▪ `Static` `Readonly` **CLOSED**: ``"CLOSED"``

Emitted when the websocket is closed.

#### Defined in

[events.ts:11](https://github.com/novagen/smhi-thunder/blob/362300b/src/events.ts#L11)

___

### ERROR

▪ `Static` `Readonly` **ERROR**: ``"ERROR"``

Emitted if an error occurs.

#### Defined in

[events.ts:3](https://github.com/novagen/smhi-thunder/blob/362300b/src/events.ts#L3)

___

### HEARTBEAT

▪ `Static` `Readonly` **HEARTBEAT**: ``"HEARTBEAT"``

Emitted when a heartbeat is received.

#### Defined in

[events.ts:7](https://github.com/novagen/smhi-thunder/blob/362300b/src/events.ts#L7)

___

### OPENED

▪ `Static` `Readonly` **OPENED**: ``"OPENED"``

Emitted when the websocket is opened.

#### Defined in

[events.ts:9](https://github.com/novagen/smhi-thunder/blob/362300b/src/events.ts#L9)

___

### STARTED

▪ `Static` `Readonly` **STARTED**: ``"STARTED"``

Emitted when the client is started.

#### Defined in

[events.ts:15](https://github.com/novagen/smhi-thunder/blob/362300b/src/events.ts#L15)

___

### STOPPED

▪ `Static` `Readonly` **STOPPED**: ``"STOPPED"``

Emitted when the client is stopped.

#### Defined in

[events.ts:17](https://github.com/novagen/smhi-thunder/blob/362300b/src/events.ts#L17)

___

### STRIKE

▪ `Static` `Readonly` **STRIKE**: ``"STRIKE"``

Emitted when a lightning strike is received.

#### Defined in

[events.ts:5](https://github.com/novagen/smhi-thunder/blob/362300b/src/events.ts#L5)

___

### TIMEOUT

▪ `Static` `Readonly` **TIMEOUT**: ``"TIMEOUT"``

Emitted when a timeout occurs. The client will try to reconnect.

#### Defined in

[events.ts:19](https://github.com/novagen/smhi-thunder/blob/362300b/src/events.ts#L19)

___

### UNAUTHORIZED

▪ `Static` `Readonly` **UNAUTHORIZED**: ``"UNAUTHORIZED"``

Emitted when the websocket connection was unauthorized.

#### Defined in

[events.ts:13](https://github.com/novagen/smhi-thunder/blob/362300b/src/events.ts#L13)
