# Technic used

<br>

> As everyone can notice, there is a lot of files coming with the leak, and therefore it get you lost kind of fast within the folder. To make easier the extraction of important informations, the use of linux built-in command as been very useful. Here some of the command used the most.

<br>

## Commands

Dump readable text from binaries, keep only the line containing more than 10 characters and save to a texte file.
```
strings -n 10 $binary > dumped.txt
```

Dump readable text from binaries but only print the part you are looking for. Replace `/api/v1/` by what you want to search.
```
strings -n 10 $binary | grep "/api/v1/"
```

Find all ELF binaries within a directory.
```
find /path/to/directory -type f -exec file {} \; | grep ELF
```

> More to come, obviously.

<hr><br>

# Tools used

...
