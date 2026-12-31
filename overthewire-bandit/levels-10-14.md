## OverTheWire: Bandit (Levels 10–14)

| Level | Challenge | Command(s) Used | Key Takeaway |

| 10 | Base64-encoded data | `base64 -d data.txt` | Decoding Base64 strings from the terminal |
| 11 | ROT13 cipher | `cat data.txt \| tr 'A-Za-z' 'N-ZA-Mn-za-m'` | Character translation with `tr` |
| 12 | Hexdump + nested compression | `mktemp -d`, `xxd -r`, `file`, `gzip -d`, `bzip2 -d`, `tar -xf` | Reversing hexdumps (`xxd -r`) and checking `file` before each decompression layer |
| 13 | Private SSH key auth | `scp -P 2220 ...`, `chmod 600 sshkey.private`, `ssh -i sshkey.private bandit14@... -p 2220` | Copying files with `scp -P`, locking key permissions (`600`), and authenticating with `ssh -i` |
| 14 | Local network service | `nc localhost 30000` | Connecting to a local TCP port with Netcat (`nc`) |
