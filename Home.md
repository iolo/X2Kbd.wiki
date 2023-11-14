## 참고자료

- https://github.com/cloudree/X2Kbd : x2 keyboard -> arduino -> usb
- https://github.com/Harvie/ps2dev ps2 <-> arduino
- https://github.com/freedelity/ps2-keyboard/ ps2 <-> arduino
- https://github.com/PaulStoffregen/PS2Keyboard ps2 -> arduino (x)
- https://github.com/techpaul/PS2KeyRaw ps2 -> arduino (x)
- https://github.com/techpaul/PS2KeyAdvanced ps2 -> arduino, full version of PS2KeyAdvanced
- https://github.com/techpaul/PS2KeyMap international scan code tables for PS2KeyRaw and PS2KeyAdvanced
- https://gist.github.com/DorianRudolph/ca283dfdfd185bc812b7 ps2 -> arduino -> usb
- https://github.com/kolsys/PS2USBConverter ps2 -> arduino -> usb
- https://forum.arduino.cc/t/using-an-arduino-as-a-ps-2-keyboard/385990
- https://forum.arduino.cc/t/ps2-keyboard-emulator/19297
- https://forum.arduino.cc/t/how-to-make-arduino-uno-appear-as-a-reverse-ps-2-keyboard/698742
- https://dduino.blogspot.com/2011/11/arduino-ps2-emulator-computer-control.html maybe origin of ps2dev?
- https://electronics.stackexchange.com/questions/15534/arduino-ps-2-keyboard-emulator-issues maybe origin of ps2dev?

### msx-cpc400(x2) keyboard matrix

<img src="https://github.com/iolo/X2Kbd/assets/77693/0cd6f8dc-5550-4d19-99ca-aa4c30636075" width="80%">

## 변환 규칙

- msx -> ps/2
	- **1:1** msx, ps/2 양쪽에서 조합키 없이 누를 수 있는 경우
		- `A`..`Z`, `0`..`9` -> `A`..`Z`, `0`..`9` 그대로 
		- `up`, `down`, `left`, `right` -> ... 그대로
		- `return`, `esc`, `ins` -> ... 그대로
		- `shift`, `ctrl`, `caps`, `한글` -> ... 그대로
		- keypad `0`..`9`, `+`, `-`, `*`, `/`, `.` -> ... 그대로
	- **1:N** msx에서는 조합키 없이 누를 수 있지만, ps/2에서는 조합키와 함께 눌러야 하는 경우
		- `@` -> `shift`+`2`
		- `^` -> `shift`+`6`
		- `_` -> `shift`+`-`
		- `:` -> `shift`+`;`
	- **N:1** msx에서는 조합키와 함께 눌러야 하지만, ps/2에서는 조합키 없이 누를 수 있는 경우
		- `shift`+`F1`..`F5` -> `F6`..`F10` **TODO** 그럼 ps/2의 shift-F1은 어떻게 입력하지?
		- `=` `shift`+`-` -> `=`
		- `'` `shift`+`7` -> `'` quote
		- `` ` `` `shift`+`@` -> `` ` `` backtick
	- **N:M** msx, ps/2 양쪽에서 조합키와 함께 눌러야 하는 경우
		- `"` `shift`+`2` -> `shift`+`'` quote
		- `&` `shift`+`6` -> `shift`+`7`
		- `(` `shift`+`8` -> `shift`+`9`
		- `)` `shift`+`9` -> `shift`+`0`
		- `+` `shift`+`;` -> `shift`+`=` 
		- `*` `shift`+`:` -> `shift`+`8`
		- `shift`+`0` -> ???
	- msx에만 있는 경우: **매우 유용함!** ps/2에만 있는 다른 키로 변환
		- `graph` -> `alt`?
		- `select` -> ???
		- `stop` -> ???
		- keypad `,` -> ???
	- ps/2에만 있는 경우: msx에서 조합키로 입력???
		- `F11`..`F12`
		- `print_screen`
		- `scroll_lock`
		- `pause` / `break`
		- `page_up` / `page_down`
		- `windows`(`gui`)
		- `menu`

<img src="https://github.com/iolo/X2Kbd/assets/77693/762c30c1-99f3-40a9-90e3-be2836d72dd9" width="80%">
