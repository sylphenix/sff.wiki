## Tips and Tricks


### Move a quarter page
Press `Ctrl`+`j`/`Down` to move down or `Ctrl`+`k`/`Up` to move up a quarter of a page. This quick navigation can significantly improve efficiency when browsing.

### Scroll an eighth of the file list
When the current directory contains a large number of files (e.g., tens of thousands), browsing through them page by page can be time-consuming. In such cases, you can press `F` to scroll forward or `B` to scroll backward by an eighth of the file list. This allows you to quickly skim through the files.

### Type-to-navigate
This feature is implemented through Quick Find. Press `f` to activate Quick Find, then enter a matching string to quickly locate the desired directory. Press `Tab` to enter the directory and clear the input string, then start the next matching operation. If the first character entered in Quick Find is `/`, sff will jump to the root directory. You can also paste a path from the system clipboard into Quick Find to navigate to it, provided the path exists.

### Select files downward or upward
Press `J` / `Shift`+`Down` to select the current file and move downward, or `K` / `Shift`+`Up` to select and move upward. This allows you to conveniently select files continuously in either direction.

### Range selection
Move to the start file and press `m`. The details of the file will be highlighted in reverse as a marker. Then, move to the end file and press `m` again. All files between the start and end files will be selected. If you press `M` at the end file, all files between the start and end files will be deselected.

### View Options
Press `o` to bring up the View Options menu, where you can configure the display settings, sorting method, and detail columns for the current tab view. The currently enabled options are highlighted in reverse on the menu. Press the character indicated in parentheses to set the corresponding option.

### Change the default editor
By default, sff uses `vi` as its editor. You can change the default editor by setting the `EDITOR` environment variable. For example, to use `nano` in `bash` or `sh`, run:
```
export EDITOR=nano
```
To make this change persistent, add the above line to your shell's configuration file (e.g., `.bashrc`, `.zshrc`).

### Copy/Cut and paste files
Press `Alt`+`y` to copy or `Alt`+`x` to cut files. Navigate to the target directory and press `Alt`+`p` to paste the files. Copy/cut and paste operations can apply across different tabs and different sff instances. You can copy files in one sff instance and paste them in another instance.

### Copy and paste multiple times
After copying, press `Alt`+`P`(uppercase) to paste while retaining the copy buffer. This allows you to paste the copied files again in other locations. You can press `Alt`+`v` to view the buffer or `Alt`+`V`(uppercase) to clear it.

### Batch create files and directories
In the target directory, press `Alt`+`n`, enter filenames (append `/` for directories) in the editor, one per line, then save and exit. File names can also include paths, and any non-existent directories in the path will be automatically created. For example, entering:
```
foo1
foo2/
foo3/foo4
foo5/foo6/
```
will create the directories foo2, foo3, foo5, foo5/foo6, as well as the files foo1 and foo3/foo4.

### Batch rename
Select the files you want to rename, then press `Alt`+`r`. The filenames will be listed in the editor, where you can edit them directly. After making your changes, save and exit the editor. If the selected files are located in different directories, the editor will list their full paths. The parts of the paths before the filenames are only for reference, and modifying or deleting them will not affect the renaming result. Everything before the last `/` in each line will be discarded before the renaming process.

### Batch modify permissions or ownership
Select the files you want to modify and press `Alt`+`m`. Enter the desired permissions or ownership:

- For permissions, input a mode string (e.g., `a+w`, `644`), which corresponds to the modes parameter of the `chmod` command.
- For ownership, input owner:group (e.g., `cat:wheel`), which corresponds to the owner:group parameter of the `chown` command.

The program automatically determines whether to use chmod or chown based on whether the input contains a colon `:`. To apply the changes recursively to subdirectories, prefix the input with `-R` (e.g., `-R 644` or `-R cat:wheel`), which works for both chmod and chown.

### Undo and Redo
sff supports undoing or redoing the last file operation. Supported operations include:

- Create new files/directories
- Copy-paste
- Cut-paste
- Rename
- Duplicate

After performing any of the above operations, you can press `Alt`+`u` to undo the action. To redo an undone operation, press `Alt`+`U`(uppercase). Undo and redo actions apply across different tabs and even different sff instances. For example, a file operation performed in one sff instance can be undone or redone in another instance.

### Sudo mode
When sff is run as a regular user, pressing `Ctrl`+`t` switches to sudo mode. In this mode, the following operations are be executed with superuser (root) privileges:

- All extension functions (including copy, move, delete, etc.)
- File editing

All other operations are still performed by the current user. Press `Ctrl`+`t` again to exit sudo mode.

### Advanced Search
Press `Alt`+`f` to access the advanced search function, which is implemented using the `find` command. It requires two inputs:

 1. Filename pattern: This is passed to the `-name` option of the `find` command. So remember to use wildcards when necessary. For example, to search for files containing `lib` in their name, enter `*lib*` instead of just `lib`. If you do not want to search by filename, enter `*` to match all files.
 2. Additional search options: Here, you can provide more options for the `find` command, such as `-size +4k` to search for files larger than 4KB. If no additional options are needed, leave this field blank and press `Enter`.

After both inputs are provided, the executed command will be: 
```
find ./ input2 -name "input1"
```
The search results are sent back to sff and listed in the fifth tab, where you can further process them.

### Quickly locate a file with fzf
This feature requires `fzf`. Press `Alt`+`F` to run `fzf` in the current directory and enter a fuzzy-matching string to quickly find a file. Press `Enter` to locate the file in sff, or press `Esc` to cancel.

### View disk usage of directories
Select the directories (or files) you want to check, then press `Alt`+`I`(uppercase). sff will list the disk space usage of each selected directory (or file), sorted from smallest to largest, and also display the total space occupied.
