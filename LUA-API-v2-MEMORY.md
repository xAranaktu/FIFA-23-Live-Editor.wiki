# MEMORY

Provides access to the process memory.

[memory.lua](https://github.com/xAranaktu/FIFA-23-Live-Editor/tree/main/lua/libs/v2/imports/memory.lua)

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
## ReadChar
## ReadBool
## ReadShort
## ReadInt
## ReadFloat
## ReadQword
## ReadPointer
## ReadString