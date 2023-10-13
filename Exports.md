# smhi-thunder

## Table of contents

### Classes

- [Client](../wiki/Client)
- [Events](../wiki/Events)

### Type Aliases

- [Config](../wiki/Exports#config)
- [Meta](../wiki/Exports#meta)
- [Position](../wiki/Exports#position)
- [Strike](../wiki/Exports#strike)

## Type Aliases

### Config

Ƭ **Config**: `Object`

ThunderClient configuration.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `interval` | `number` |
| `password` | `string` \| `undefined` |
| `timeout` | `number` |
| `url` | `string` |
| `username` | `string` \| `undefined` |

#### Defined in

[types/config.ts:4](https://github.com/novagen/smhi-thunder/blob/f219b93/src/types/config.ts#L4)

___

### Meta

Ƭ **Meta**: `Object`

Lightning strike meta data.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `cloudIndicator` | `number` |
| `peakCurrent` | `number` |

#### Defined in

[types/smhi/Meta.ts:4](https://github.com/novagen/smhi-thunder/blob/f219b93/src/types/smhi/Meta.ts#L4)

___

### Position

Ƭ **Position**: `Object`

Lightning strike position.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `lat` | `number` |
| `lon` | `number` |
| `proj` | `string` |

#### Defined in

[types/smhi/Position.ts:4](https://github.com/novagen/smhi-thunder/blob/f219b93/src/types/smhi/Position.ts#L4)

___

### Strike

Ƭ **Strike**: `Object`

Lightning strike data.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `countryCode` | `string` |
| `meta` | [`Meta`](../wiki/Exports#meta) |
| `pos` | [`Position`](../wiki/Exports#position) |
| `time` | `string` |

#### Defined in

[types/smhi/Strike.ts:7](https://github.com/novagen/smhi-thunder/blob/f219b93/src/types/smhi/Strike.ts#L7)
