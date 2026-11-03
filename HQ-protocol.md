If you are an emulator developer and want to support piuGBA's [HQ mode](https://github.com/afska/piugba/wiki/Admin#hq-audio--video), the game requests files in the `piuGBA_audios` and `piuGBA_videos` directories, using the following protocol:

```c
#pragma once

#pragma GCC system_header

// EmulatorFS
// https://github.com/afska/mgba-fs

#define EMULATORFS_REG_FS_ENABLE (*(volatile unsigned short*)0x4FFF800)
#define EMULATORFS_REG_FS_FILENAME_LO (*(volatile unsigned short*)0x4FFF802)
#define EMULATORFS_REG_FS_FILENAME_HI (*(volatile unsigned short*)0x4FFF804)
#define EMULATORFS_REG_FS_OFFSET_LO (*(volatile unsigned short*)0x4FFF806)
#define EMULATORFS_REG_FS_OFFSET_HI (*(volatile unsigned short*)0x4FFF808)
#define EMULATORFS_REG_FS_SIZE (*(volatile unsigned short*)0x4FFF80A)
#define EMULATORFS_REG_FS_OUT_ADDRESS_LO (*(volatile unsigned short*)0x4FFF80C)
#define EMULATORFS_REG_FS_OUT_ADDRESS_HI (*(volatile unsigned short*)0x4FFF80E)
#define EMULATORFS_REG_FS_OUT_SUCCESS (*(volatile unsigned short*)0x4FFF810)

#define EMULATORFS_CMD_READ_FILE 0
#define EMULATORFS_CMD_GET_SIZE 1
#define EMULATORFS_CMD_READ_DIR 2

#define EMULATORFS_FS_ENTRY_NONE 0
#define EMULATORFS_FS_ENTRY_FILE 1
#define EMULATORFS_FS_ENTRY_DIRECTORY 2

#define EMULATORFS_MAX_READ_LENGTH 65535

inline unsigned emulatorfs_enable() {
  EMULATORFS_REG_FS_ENABLE = 0xF511;
  return EMULATORFS_REG_FS_ENABLE == 0x11F5;
}

inline int emulatorfs_read_file(const char* file_name,
                                unsigned offset,
                                unsigned short size,
                                unsigned char* dest) {
  if (!emulatorfs_enable())
    return -1;

  EMULATORFS_REG_FS_FILENAME_LO = (unsigned)file_name & 0xffff;
  EMULATORFS_REG_FS_FILENAME_HI = (unsigned)file_name >> 16;
  EMULATORFS_REG_FS_OFFSET_LO = offset & 0xffff;
  EMULATORFS_REG_FS_OFFSET_HI = offset >> 16;
  EMULATORFS_REG_FS_SIZE = size;
  EMULATORFS_REG_FS_OUT_ADDRESS_LO = (unsigned)dest & 0xffff;
  EMULATORFS_REG_FS_OUT_ADDRESS_HI = (unsigned)dest >> 16;
  EMULATORFS_REG_FS_OUT_SUCCESS =
      EMULATORFS_CMD_READ_FILE;  // (this write starts the read process)

  // (returns the number of read bytes, or -1)
  return EMULATORFS_REG_FS_OUT_SUCCESS == 1 ? EMULATORFS_REG_FS_SIZE : -1;
}

inline u32 emulatorfs_get_file_size(const char* file_name) {
  if (!emulatorfs_enable())
    return 0xFFFFFFFF;

  EMULATORFS_REG_FS_FILENAME_LO = (unsigned)file_name & 0xffff;
  EMULATORFS_REG_FS_FILENAME_HI = (unsigned)file_name >> 16;
  EMULATORFS_REG_FS_OFFSET_LO = 0;
  EMULATORFS_REG_FS_OFFSET_HI = 0;
  EMULATORFS_REG_FS_SIZE = 0;
  EMULATORFS_REG_FS_OUT_SUCCESS = EMULATORFS_CMD_GET_SIZE;

  return EMULATORFS_REG_FS_OUT_SUCCESS == 1
             ? (EMULATORFS_REG_FS_OUT_ADDRESS_HI << 16) |
                   EMULATORFS_REG_FS_OUT_ADDRESS_LO
             : 0xFFFFFFFF;
}

inline int emulatorfs_read_directory(const char* directory,
                                     unsigned index,
                                     char* name,
                                     unsigned short name_size) {
  if (!emulatorfs_enable() || name_size == 0)
    return EMULATORFS_FS_ENTRY_NONE;

  EMULATORFS_REG_FS_FILENAME_LO = (unsigned)directory & 0xffff;
  EMULATORFS_REG_FS_FILENAME_HI = (unsigned)directory >> 16;
  EMULATORFS_REG_FS_OFFSET_LO = index & 0xffff;
  EMULATORFS_REG_FS_OFFSET_HI = index >> 16;
  EMULATORFS_REG_FS_SIZE = name_size;
  EMULATORFS_REG_FS_OUT_ADDRESS_LO = (unsigned)name & 0xffff;
  EMULATORFS_REG_FS_OUT_ADDRESS_HI = (unsigned)name >> 16;
  EMULATORFS_REG_FS_OUT_SUCCESS = EMULATORFS_CMD_READ_DIR;

  return EMULATORFS_REG_FS_OUT_SUCCESS;
}
```

To read the first 100 bytes of a file:

```cpp
if (emulatorfs_enable()) {
	unsigned char bytes[100];
	int bytes_read = emulatorfs_read_file("hello.txt", 0, 100, bytes);
}
```

To retrieve the size of a file:

```cpp
if (emulatorfs_enable()) {
	unsigned file_size = emulatorfs_get_file_size("hello.txt");
}
```

To list a directory:

```cpp
if (emulatorfs_enable()) {
	char name[256];
	for (unsigned index = 0; ; index++) {
		int type = emulatorfs_read_directory(".", index, name, sizeof(name));
		if (type == EMULATORFS_FS_ENTRY_NONE)
			break;

		if (type == EMULATORFS_FS_ENTRY_DIRECTORY)
			onDirectory(name);
		else
			onFile(name);
	}
}
```

For an example implementation, check out [mgba-fs](https://github.com/afska/mgba-fs).