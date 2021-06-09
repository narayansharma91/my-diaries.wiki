* [Important Linux Commands](https://github.com/narayansharma91/my-diaries/wiki/Linux#important-linux-commands)
* [Linux Permission](https://github.com/narayansharma91/my-diaries/wiki/Linux#linux-permission)
* [Find Commands](https://github.com/narayansharma91/my-diaries/wiki/Linux#find-commands)
* [GREP Commands](https://github.com/narayansharma91/my-diaries/wiki/Linux#grep-commands)

Important Linux Commands:
### Important Linux Commands:
* `pwd`: print working directory (absolute path)
* `cal`: Display Current month calendar
* `ls`: list the files and directory (eg. `ls /home/narayan/`)
* `cd` : change the directory location.
 * `cd -` : go to previous directory
 * `cd /` : go to root directory
* `ls -s <directory/file> <softlink>`: create softlink of the file or directory
* `which <application/binary>`: eg. `which firefox` identify the location of executable file for specified binary.
* `ps -ef | grep "node"`: find the process started with node.
* `hostname`: get system hostname
* `top`: get top process and CPU & memory useses by each process.
* `tree`: view directory/file hierarchy structure. 

### Linux Permission
The leftmost digit represents the owner. The middle digit represents the group. The rightmost digit represents the others

* 0: No permission
* 1: Execute permission
* 2: Write permission
* 3: Write and execute permissions
* 4: Read permission
* 5: Read and execute permissions
* 6: Read and write permissions
* 7: Read, write and execute permissions

eg. chmod -R 644 (read & write permission for owner, read permission to group & read permission to other)

### Find Commands
You can search the files/directory using the find command in a various ways.
* `find <directory> -type <file/directory> -name <flename>`: find the file or directory on with given name in given directory.
   
  * `find . -type f -name test.txt`: find the test.txt file only in the current directory.
  * `find . -type d -name "project*"`: find the directory start which name starts with the project.
  * `find . -type f -perm 0644 -print`: find the files which permission is set 644.
  * `find . -type f -name text.txt -exec rm -f`: find the file with text.txt and run the Linux command (eg. remove the file)

For details: https://www.tecmint.com/35-practical-examples-of-linux-find-command/

### GREP Commands
find the text in a file.
* `grep "<text>" <filename>`: find the specific text in given file.
* `grep -n "hi" filename.txt`: find the hi text and print the line number of the file.

### Cat Commands
used to read the files
* `cat -n <filename>`: display content of file with line number.
* `cat -b <filename`: display content of the file with the line number for non-blank content.



