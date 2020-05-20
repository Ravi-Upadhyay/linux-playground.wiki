# Working with vi editor

`vi/vim` (vi improved) is very common terminal based editor among UNIX operating systems. It is lightweight and comparatively easy to use. Another such popular utility is `nano`.
___

## Index

- [Starting vi](#start)
- [Operation modes](#op-mode)
  - Command mode
  - Insert mode
- [Best practices](#best-practices)
- [Resources Over Web](#resources)
- [To do list](#to-do)

___


## Starting vi<a name="start"></a>

1. **Start Editing New/Existing File**

- In case file already exists, will open that. Otherwise will create a new file.
- `tilde(~)` symbol represents unused line. If it is not, then there might be some space or new-line character or some other non-viewable character present in that line.

```bash
vi /path-of-file-to-start/
```
2. **Open file in only read-only mode**

- Only difference in this case that file will be opened in read-only mode.

```bash
vi -R /path-of-file-to-start/
## alternative
view /path-of-file-to-start/

```
___

## Operation modes<a name="op-mode"></a>

- There are two operation modes.
  1. __Command Mode:__ Everything you type is basically a command. To perform administrative tasks `cut`, `copy`, `paste`, `save`, `find & replace` and `move across`.
  2. __Insert Mode:__ Everything you type is interpreted as input and inserted into the file. 
- You always start in `Command Mode`. You can go into `Input Mode` by pressing `i-key`. Pressing `Esc-key` will bring you back in `Command Mode`. If not sure always you can `Double tap Esc-key` to return to `Command Mode`.
- Useful Commands: 
  - `:w` command is used to save the content.
  - `:q` command is used to quit. They can be used together to for example to save and quit you can use `:wq`
___

## Best Practices<a name="best-practices"></a>

1. <!-- link/list the best practices related to this -->

___

## Resources Over Web<a name="resources"></a>

1. [Tutorial Point Tutorial](https://www.tutorialspoint.com/unix/unix-vi-editor.htm)
2. [Beginner's guide - How to Geek](https://www.howtogeek.com/102468/a-beginners-guide-to-editing-text-files-with-vi/)

___

## To do list<a name="to-do"></a>

1. <!-- list of the to do points about this document, till the document is not completed -->
