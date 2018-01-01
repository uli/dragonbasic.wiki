Welcome to the dragonbasic wiki!

Known Bugs or issues:

- Checking the condition of a string to be empty (Ie. "") causes MF to generate a segmentation fault.

- Setting a string to be empty (Ie. "") causes MF to generate a segmentation fault.

- Cannot make strings as local variables.

- 'PlayMusic' command produces a clicking sound when music loop is restarted (Does not exist in original Dragon Basic). Workaround: Replace 'PlayMusic' code from 'sound.f' with the original Dragon Basic code and the clicking sound will only occur on first loop. To further eliminate the initial first loop click sound, paste a copy of the interrupt code immediately after the 'PlayMusic' code to bypass the first loop entirely.

- Empty Sub/End Sub blocks produce the error 'mf: MF.cpp:2328: void Parser::codeAsm(const char*, const char*, const char*, const char*, const char*, const char*, const char*): Assertion `!skip_push' failed.'

- Sometimes a Sub/End Sub will produce the error 'mf: MF.cpp:3688: void Parser::parseAll(): Assertion `!currently_naked' failed.' with no real indication as to why. Workaround: Adding a "Log" statement to the method seems to resolve this issue. Might be connected with the empty Sub/End Sub issue in some way.

- Leaving a space between variable name and array index causes unhelpful 'line 1: Unknown token? 1' error. Always says 'line 1' instead of where the error occurs.

- Spaces between function names and parameter lists cause 'Expected token? EOL' errors when the original Dragon Basic allows it. Ie: 'Sub myFunction (myParameter)' vs 'Sub myFunction(myParameter)'. This might be design intent, but at the very least it took a while to figure out that 'Expected token? EOL' was talking about the space.

- The interrupt function 'onVCount' should accept two paramters; The interrupt to fire and the scan line to fire the interrupt on. The documentation confirms this, but the actual 'interrupts.dbc' file only specifies one parameter (the interrupt to fire). The user can't select which scanline to fire on.