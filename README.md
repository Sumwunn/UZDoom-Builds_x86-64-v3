# UZDoom Builds - x86-64-v3 (Win64)

**Use these builds at your own risk. Only quick testing was performed!!**

### Install
1. Install official UZDoom v4.14.3.
2. Download release from here and replace UZDoom.exe & ZMusic.dll.
3. Enjoy.

### Notes

UZDoom.exe compiled with -march=x86-64-v3 (clang-cl) w/ LLVM PGO data.

ZMusic.dll compiled with -march=x86-64-v3 (clang-cl).

On 5800X3D, Sunder MAP10 w/ G.C went from 88 -> 94 FPS. Not bad for no source code tweaks. Need to test znver3 properly.

### LLVM PGO Scenario

Used God Complex & various Sunder maps to build the profile data, with lots going on.
