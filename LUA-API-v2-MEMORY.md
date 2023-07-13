# MEMORY

Provides access to the process memory.

[memory.lua](https://github.com/xAranaktu/FIFA-23-Live-Editor/tree/main/lua/libs/v2/imports/memory.lua)

## Fields

This class doesn't have any fields.

## Methods

*Writing to process memory:*

* [WriteBytes](#WriteBytes)
* [WriteShort](#WriteShort)
* [WriteInt](#WriteInt)
* [WriteFloat](#WriteFloat)
* [WriteQword](#WriteQword)
* [WriteString](#WriteString)

*Reading from process memory:*

* [ReadBytes](#ReadBytes)
* [ReadChar](#ReadChar)
* [ReadBool](#ReadBytes)
* [ReadShort](#ReadShort)
* [ReadInt](#ReadInt)
* [ReadFloat](#ReadFloat)
* [ReadQword](#ReadQword)
* [ReadPointer](#ReadPointer)
* [ReadMultilevelPointer](#ReadMultilevelPointer)
* [ReadString](#ReadString)

## WriteBytes

*Writes bytes to process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
bool MEMORY:WriteBytes(unsigned __int64 address, unsigned __int8[] value)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address where the data should be written |
| [unsigned __int8[]](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | value | Array of bytes that should be written to given address |

> *Returns*

Returns *true* if the data was successfully written

> *Example*

```
-- MEMORY:WriteBytes
```

## WriteShort

*Writes short number to process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
bool MEMORY:WriteShort(unsigned __int64 address, __int16 value)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address where the data should be written |
| [__int16](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | value | Short int value to write |

> *Returns*

Returns *true* if the data was successfully written

> *Example*

```
-- MEMORY:WriteShort
```

## WriteInt

*Writes int to process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
bool MEMORY:WriteInt(unsigned __int64 address, __int32 value)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address where the data should be written |
| [__int32](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | value | Int value to write |

> *Returns*

Returns *true* if the data was successfully written

> *Example*

```
-- MEMORY:WriteInt
```

## WriteFloat

*Writes float to process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
bool MEMORY:WriteFloat(unsigned __int64 address, float value)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address where the data should be written |
| [float](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | value | float value to write |

> *Returns*

Returns *true* if the data was successfully written

> *Example*

```
-- MEMORY:WriteFloat
```

## WriteQword

*Writes qword to process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
bool MEMORY:WriteQword(unsigned __int64 address, __int64 value)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address where the data should be written |
| [__int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | value | qword value to write |

> *Returns*

Returns *true* if the data was successfully written

> *Example*

```
-- MEMORY:WriteQword
```

## WriteString

*Writes string to process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
bool MEMORY:WriteString(unsigned __int64 address, string value)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address where the data should be written |
| string | value | String to write |

> *Returns*

Returns *true* if the data was successfully written

> *Example*

```
-- MEMORY:WriteString
```

## ReadBytes

*Reads bytes from process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
unsigned __int8[] MEMORY:ReadBytes(unsigned __int64 address, unsigned __int64 count)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address from where the data should be read |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | count | Number of bytes to read |

> *Returns*

Returns [unsigned __int8[]](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) (array of bytes) read from the game process.

> *Example*

```
-- MEMORY:ReadBytes
```

## ReadChar

*Reads byte/char from process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
unsigned __int8 MEMORY:ReadChar(unsigned __int64 address)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address from where the data should be read |


> *Returns*

Returns [unsigned __int8](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) read from the game process.

> *Example*

```
-- MEMORY:ReadChar
```

## ReadBool

*Reads bool from process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
bool MEMORY:ReadBool(unsigned __int64 address)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address from where the data should be read |


> *Returns*

Returns *bool* read from the game process.

> *Example*

```
-- MEMORY:ReadBool
```

## ReadShort

*Reads short int from process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
__int16 MEMORY:ReadShort(unsigned __int64 address)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address from where the data should be read |


> *Returns*

Returns [__int16](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) read from the game process.

> *Example*

```
-- MEMORY:ReadShort
```

## ReadInt

*Reads int from process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
__int32 MEMORY:ReadInt(unsigned __int64 address)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address from where the data should be read |


> *Returns*

Returns [__int32](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) read from the game process.

> *Example*

```
-- MEMORY:ReadInt
```

## ReadFloat

*Reads float from process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
float MEMORY:ReadFloat(unsigned __int64 address)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address from where the data should be read |


> *Returns*

Returns [float](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) read from the game process.

> *Example*

```
-- MEMORY:ReadFloat
```

## ReadQword

*Reads qword from process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
__int64 MEMORY:ReadQword(unsigned __int64 address)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address from where the data should be read |


> *Returns*

Returns [__int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) read from the game process.

> *Example*

```
-- MEMORY:ReadQword
```

## ReadPointer

*Reads pointer from process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
__int64 MEMORY:ReadPointer(unsigned __int64 address)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address from where the data should be read |


> *Returns*

Returns [__int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) read from the game process.

> *Example*

```
-- MEMORY:ReadPointer
```

## ReadMultilevelPointer

*Reads multi level pointer from process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
__int64 MEMORY:ReadMultilevelPointer(unsigned __int64 address, unsigned __int32[] offsets)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address from where the data should be read |
| [unsigned __int32[]](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | value | Array of offsets |


> *Returns*

Returns [__int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) read from the game process.

> *Example*

```
-- MEMORY:ReadMultilevelPointer
```

## ReadString

*Reads string from process at given memory address*
*May crash your game if the given memory address is invalid*

> *Declaration*

```
string MEMORY:ReadString(unsigned __int64 address)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned __int64](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | address | Address from where the data should be read |


> *Returns*

Returns string read from the game process.

> *Example*

```
-- MEMORY:ReadString
```