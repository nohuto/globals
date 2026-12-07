# Globals

Global = data object stored at a fixed location, created via [bin-decomp](https://github.com/nohuto/bin-decomp).

Used for the [diff](https://noverse.dev/diff) section, note that the init value doesn't always equal the current value, as for example the PE has `KeMaximumIncrement = 0`, and during the kernel init it gets changed:

```cpp
// 11-23H2/ntoskrnl.exe/KeMaximumIncrement.cpp
int KeMaximumIncrement = 0x00000000; // 0

// 11-23H2/ntoskrnl.exe/_index.tsv (name, rva, section, file)
KeMaximumIncrement	0xD1EA54	ALMOSTRO	KeMaximumIncrement.cpp

lkd> dd KeMaximumIncrement L1
fffff805`4591ea54  0002625a
```

## Versions & Build Reference

| Folder | Name | Build number | File version |
|---|---|---|---|
| `10-1507` | Windows 10 1507 | `10240` | `10240` |
| `10-1511` | Windows 10 1511 | `10586` | `10586` |
| `10-1607` | Windows 10 1607 | `14393` | `14393` |
| `10-1703` | Windows 10 1703 | `15063` | `15063` |
| `10-1709` | Windows 10 1709 | `16299` | `16299` |
| `10-1803` | Windows 10 1803 | `17134` | `17134` |
| `10-1809` | Windows 10 1809 | `17763` | `17763` |
| `10-1903` | Windows 10 1903 | `18362` | `18362` |
| `10-1909` | Windows 10 1909 | `18363` | `18362`, enablement package |
| `10-2004` | Windows 10 2004 | `19041` | `19041` |
| `10-20H2` | Windows 10 20H2 | `19042` | `19041`, enablement package |
| `10-21H1` | Windows 10 21H1 | `19043` | `19041`, enablement package |
| `10-21H2` | Windows 10 21H2 | `19044` | `19041`, enablement package |
| `10-22H2` | Windows 10 22H2 | `19045` | `19041`, enablement package |
| `11-21H2` | Windows 11 21H2 | `22000` | `22000` |
| `11-22H2` | Windows 11 22H2 | `22621` | `22621` |
| `11-23H2` | Windows 11 23H2 | `22631` | `22621`, enablement package |
| `11-24H2` | Windows 11 24H2 | `26100` | `26100` |
| `11-25H2` | Windows 11 25H2 | `26200` | `26100`, enablement package |
| `11-26H1` | Windows 11 26H1 | `28000` | `28000` |
