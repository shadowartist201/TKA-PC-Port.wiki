The CSO effect files extracted from Xbox 360 binaries don't follow the normal bytecode structure described [here](http://timjones.io/blog/archive/2015/09/02/parsing-direct3d-shader-bytecode). To my knowledge, there is no documentation. So here's my best attempt at reverse engineering the file format.

Xbox 360 CSO files are in Big Endian. This analysis will be in Little Endian.

CSO Section 1:
- 4 byte header, always `0xBC 0xF0 0x0B 0xCF`
- Some settings
- 4 bytes, usually `0xFE 0xFF 0x09 0x01`
- More settings
- Variables:
- -- Variable name
- -- `0x00` padding to get variable name to multiple of 4 bytes
- -- Variable info/settings

CSO Section 2:
- 16 bytes of something
- 8 DWORDs, always `0x04 0x18 0x00 0x00 0x30 0x4C 0x00 0x00`
- Variable size something
- 4 DWORDs, always `0x00 0x01 0x5D 0x00`
- 8 bytes of something
- 7 DWORDs, always `0x00 0x01 0x00 0x00 0xFFFFFFFF 0x00 0x00`
- Variable size something

CSO Section 3:
- More variables
- Shader version as String (ex: `ps_3_0 2.0.11626.0`)

CSO Section 4:
- 16 bytes of something
- 4 byte integer, number of DWORDs in next section
- DWORD section
- [Optional] 4 byte integer, number of DWORDs in next section
- [Optional] DWORD section 2
- 1 DWORD, always `0x40`
- 4 byte integer, size of shader data
- 64 bytes of something
- 52 bytes of something (settings?)
- Shader data section, probably bytecode
- 12 byte footer, always `0x00 0x00 0x00`

