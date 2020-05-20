# Working with vi editor

`vi/vim` (vi improved) is very common terminal based editor among UNIX operating systems. It is lightweight and comparatively easy to use. Another such popular utility is `nano`.

___

## Notes (Cheatsheet)

|#    |Purpose/Function           |Command                                                                      |
|:----|:--------------------------|:----------------------------------------------------------------------------|
|1.   |Start Editing File         |`vi /path/file-name.ext`                                                     |
|2.   |Start Editing (read only)  |`vi -R /path/file-name.ext` or `view /path/file-name.ext`                    |
|3.   |Switching Operation modes  |Insert Mode: `i` and Command Mode: `esc`                                     |
|4.   |Quit (without saving)      |Simple Quit: `:q` Quit ignoring changes made: `:q!`                          |
|5.   |Save or Save and Quit      |Only Save: `:w` Save and Quit: `:wq` or `ZZ`                                 |
|6.   |Save (different file)      |`:w file-name`                                                               |

___

## Explanation Index

- [Starting Vi](#start)
- [Operation Modes](#op-mode)
  - Command mode
  - Insert mode
- [Resources Over Web](#resources)
- [To do list](#to-do)

___


## Starting Vi<a name="start"></a>

1. **Start Editing New/Existing File**

- In case file already exists, will open that. Otherwise will create a new file.
- `tilde(~)` symbol represents unused line. If it is not, then there might be some space or new-line character or some other non-viewable character present in that line.

___

## Operation Modes<a name="op-mode"></a>

- There are two operation modes.
  1. __Command Mode:__ Everything you type is basically a command. To perform administrative tasks `cut`, `copy`, `paste`, `save`, `find & replace` and `move across`.
  2. __Insert Mode:__ Everything you type is interpreted as input and inserted into the file. 
- You always start in `Command Mode`. You can switch to the `Input Mode` and vice-versa. Tapping `i(keyboard)` will get you into `Input Mode`. Tapping `Esc(keyboard)` again will get you into `Command Mode`.
> Tip: Double tap `Esc(keyboard)` anytime if not sure of any mode to get back to `Command Mode`

___

## Resources Over Web<a name="resources"></a>

1. [Tutorial Point Tutorial](https://www.tutorialspoint.com/unix/unix-vi-editor.htm)
2. [Beginner's guide - How to Geek](https://www.howtogeek.com/102468/a-beginners-guide-to-editing-text-files-with-vi/)

___

## To do list<a name="to-do"></a>

1. <!-- list of the to do points about this document, till the document is not completed -->
