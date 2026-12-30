## OverTheWire: Bandit (Levels 0–9)

| Level | Challenge | Command Used | Key Takeaway |

| 0 | Connect via SSH | `ssh bandit0@bandit.labs.overthewire.org -p 2220` | Specifying non-default SSH ports with `-p` |
| 1 | Dashed filename (`-`) | `cat ./-` | Prefixing `./` so the shell doesn't treat `-` as a flag |
| 2 | Spaces in filename | `cat ./'-- files with space'` | Quoting filenames with spaces/special characters |
| 3 | Hidden files | `ls -a` | Listing dotfiles that `ls` hides by default |
| 4 | Human-readable file | `file ./*` | Identifying file types before opening them |
| 5 | File by size & permissions | `find . -type f -size 1033c ! -executable` | Filtering `find` by type, exact byte size (`c`), and negation (`!`) |
| 6 | System-wide file search | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` | Searching by owner/group and hiding errors with `2>/dev/null` |
| 7 | Keyword in huge file | `grep 'millionth' data.txt` | Searching text directly with `grep` |
| 8 | Line appearing once | `sort data.txt \| uniq -u` | Sorting before `uniq -u` to isolate unique entries |
| 9 | Readable strings in binary | `strings data.txt \| grep ==` | Extracting printable text from non-text files |

