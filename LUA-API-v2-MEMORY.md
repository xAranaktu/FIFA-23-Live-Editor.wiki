# MEMORY

Provides access to the process memory.

[memory.lua]([https://github.com/xAranaktu/FIFA-23-Live-Editor/tree/main/lua/libs/v2/imports/memory.lua])

## Methods

*Writing to process memory:*

* [WriteBytes](#WriteBytes)
* [WriteShort](#WriteShort)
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


## WriteShort
## WriteFloat
## WriteQword
## WriteString

## ReadBytes
## ReadChar
## ReadBool
## ReadShort
## ReadInt
## ReadFloat
## ReadQword
## ReadPointer
## ReadString