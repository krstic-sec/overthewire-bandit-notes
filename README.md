# 🐧 OverTheWire: Bandit — Beginner Lab Notes (Levels 0–33 — Completed)


**Date:** November 9, 2026  
**Last Updated:** December 3, 2026  
**Author:** Luka Krstić (`krstic-sec`)  
**Environment:** Ubuntu Linux (ThinkPad T560)

---

## 📝 About These Notes

When I started these notes on November 9, it was my first time seriously using the Linux terminal. I decided to start learning Linux CLI fundamentals through the **OverTheWire: Bandit** wargame. 

While working through the levels, I kept a physical notebook beside my keyboard to write down commands, error messages, and tricks I learned along the way. I created this repository to transfer my handwritten notes into digital documentation and keep track of my journey into cybersecurity.

> ⚠️ **Note:** To respect the OverTheWire rules, **no passwords, solutions, or flags are included here**. This is purely an educational log of commands, syntax pitfalls, and basic concepts.

---

## 📓 Level-by-Level Breakdown

### Level 0 ➔ Level 1: First Steps & Reading Files
- **Goal:** Connect to the remote server and read the starting file.
- **My Note:** Connect using SSH on port 2220 (`ssh bandit0@bandit.labs.overthewire.org -p 2220`). Once inside, standard files are read using the `cat` command.
- **Command:**
  ```bash
  cat readme
  ```

---

### Level 1 ➔ Level 2: The Dash `-` File Mystery
- **Goal:** Open a file that is simply named `-`.
- **My Note:** If you type `cat -`, the terminal hangs because Linux interprets `-` as standard input (`stdin`) instead of a file name. To tell the terminal it's actually a file located in the current directory, you have to add `./` in front of it.
- **Command:**
  ```bash
  cat ./-
  ```

---

### Level 2 ➔ Level 3: Spaces and Dashes in Filenames
- **Goal:** Open a file called `--spaces in this filename--`.
- **My Note:** This file has two problems at once: spaces (which trick the shell into thinking these are separate commands) and leading dashes (which look like command options). Wrapping the name in quotation marks and using `./` (or the `--` delimiter) prevents the terminal from getting confused.
- **Command:**
  ```bash
  cat -- "--spaces in this filename--"
  # or:
  cat "./--spaces in this filename--"
  ```

---

### Level 3 ➔ Level 4: Finding Hidden Files
- **Goal:** Find the hidden file inside the `inhere` folder.
- **My Note:** Running a normal `ls` shows an empty directory. Hidden files in Linux start with a dot (`.`), so you need the `-a` or `-al` switch to display them.
- **Commands:**
  ```bash
  ls -al inhere
  cat inhere/.hidden
  ```

---

### Level 4 ➔ Level 5: Inspecting File Formats
- **Goal:** Identify the only human-readable file inside several cluttered files.
- **My Note:** Instead of guessing or opening every single file with `cat`, the `file` command inspects the actual data type of the files.
- **Command:**
  ```bash
  file inhere/*
  cat inhere/-file07
  ```

---

### Level 5 ➔ Level 6: Finding Files with Specific Properties
- **Goal:** Find a file inside `inhere` that is human-readable, exactly 1033 bytes, and not executable.
- **My Note:** Doing this manually through dozens of folders is impossible. The `find` command can filter files using exact attributes. The letter `c` tells find to count size in bytes, and `!` inverts the rule (meaning NOT executable).
- **Command:**
  ```bash
  find inhere -type f -size 1033c ! -executable
  ```

---

### Level 6 ➔ Level 7: Searching the Entire System & Handling Errors
- **Goal:** Find a 33-byte file owned by user `bandit7` and group `bandit6` anywhere on the server.
- **My Note:** Searching from the root directory (`/`) prints a huge wall of `Permission denied` errors because we don't have root access. Adding `2>/dev/null` silences all the errors so only the actual result is printed on the screen.
- **Command:**
  ```bash
  find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
  ```

---

### Level 7 ➔ Level 8: Searching Inside Large Files
- **Goal:** Find the line next to the word `millionth` in `data.txt`.
- **My Note:** The file has thousands of lines. Instead of scrolling, the `grep` command grabs only the lines containing the target keyword.
- **Command:**
  ```bash
  grep "millionth" data.txt
  ```

---

### Level 8 ➔ Level 9: Finding the Unique Line
- **Goal:** Find the only line of text that occurs exactly once.
- **My Note:** The `uniq` utility only compares adjacent lines. That means you must first sort the file so duplicate lines sit next to each other, and then use `uniq -u` to extract the single unique line.
- **Command:**
  ```bash
  sort data.txt | uniq -u
  ```

---

### Level 9 ➔ Level 10: Extracting Strings from Binaries
- **Goal:** Read readable text preceded by several `=` characters inside a binary file.
- **My Note:** Opening binary data with `cat` scrambles the terminal. The `strings` command extracts only printable human characters, and piping (`|`) into `grep` lets us filter for the `=` characters.
- **Command:**
  ```bash
  strings data.txt | grep "==="
  ```

---

### Level 10 ➔ Level 11: Base64 Decoding
- **Goal:** Decode data stored in Base64 format.
- **My Note:** Simple and straightforward. Base64 is an encoding format, and the `-d` flag decodes the data back into plain text.
- **Command:**
  ```bash
  base64 -d data.txt
  ```

---

### Level 11 ➔ Level 12: ROT13 Cipher & Character Translation
- **Goal:** Decode the password stored in `data.txt`, where all lowercase and uppercase letters have been rotated by 13 positions (ROT13).
- **My Note:** Simply running `cat data.txt` prints a password-like string, but it's actually encrypted and won't work for the next level. You need to pipe (`|`) the output into the `tr` (translate) command with two character sets (`A-Za-z` mapped to `N-ZA-Mn-za-m`) to shift the letters back and reveal the real password.
- **Command:**
  ```bash
  cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
  ```

---

### Level 12 ➔ Level 13: Working in `/tmp` & Multi-Layer Decompression
- **Goal:** Reverse a hexdump and decompress a file that has been repeatedly compressed multiple times.
- **My Note:** You don't have write permissions in the home directory, so you have to work inside `/tmp`. Following the hint, I used `mktemp -d` to create a temporary folder with write access, copied `data.txt` into it, and verified it with `ls`. From there, the workflow is converting the hexdump back to binary (`xxd -r`) and iteratively checking the file type (`file`) to decompress it layer by layer (`gzip`, `bzip2`, `tar`).
- **Commands:**
  ```bash
  cd $(mktemp -d)
  cp ~/data.txt .
  ls
  xxd -r data.txt fajl
  file fajl
  # Rename with proper extension (.gz, .bz2, .tar) and decompress iteratively
  ```

---

### Level 13 ➔ Level 14: SSH Private Keys & File Permissions
- **Goal:** Authenticate into `bandit14` using a private SSH key instead of a password.
- **My Note:** Localhost SSH connections from the server are blocked, so I transferred `sshkey.private` to my machine using `scp` (uppercase `-P` for port). SSH ignores private keys if permissions are too open, so I locked the file with `chmod 600` before connecting with `-i`.
- **Commands:**
  ```bash
  scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private ~/bandit14.key
  chmod 600 ~/bandit14.key
  ssh -i ~/bandit14.key bandit14@bandit.labs.overthewire.org -p 2220
  cat /etc/bandit_pass/bandit14
  ```

---

### Level 14 ➔ Level 15: Submitting Data to a Local Network Port
- **Goal:** Send the `bandit14` password to port `30000` on `localhost`.
- **My Note:** Used `nc` (netcat) and a pipe (`|`) to transmit the password string directly over a local TCP socket.
- **Command:**
  ```bash
  cat /etc/bandit_pass/bandit14 | nc localhost 30000
  ```

---

### Level 15 ➔ Level 16: SSL/TLS Encrypted Sockets
- **Goal:** Submit the `bandit15` password to `localhost` on port `30001` using SSL/TLS encryption.
- **My Note:** Standard `nc` fails because the service expects an encrypted handshake. Used `openssl s_client` with `-ign_eof` so the connection stays open long enough to return the next password.
- **Command:**
  ```bash
  cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -ign_eof
  ```

---

### Level 16 ➔ Level 17: Port Scanning & Extracting SSH Keys
- **Goal:** Find the single SSL-enabled port between `31000` and `32000`, submit the current password, and retrieve the next private key.
- **My Note:** Used `nmap -sV` to identify which open port spoke SSL (`ssl/unknown`), piped the password via `openssl`, filtered the exact key block using `sed` (to avoid `invalid format` errors from manual copy-pasting), and transferred it via `scp`.
- **Commands:**
  ```bash
  nmap -sV -p 31000-32000 localhost
  cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:<PORT> -ign_eof 2>/dev/null | sed -n '/-----BEGIN/,/-----END/p' > /tmp/k17
  ```

---

### Level 17 ➔ Level 18: Comparing Files with `diff`
- **Goal:** Find the single modified line between `passwords.old` and `passwords.new`.
- **My Note:** The `diff` utility compares files line by line, marking the old line with `<` and the updated password with `>`.
- **Command:**
  ```bash
  diff passwords.old passwords.new
  ```

---

### Level 18 ➔ Level 19: Bypassing `.bashrc` Auto-Logout
- **Goal:** Read `readme` when `.bashrc` immediately terminates interactive SSH logins (`Byebye !`).
- **My Note:** Passing the read command directly inside the `ssh` call executes it before the interactive shell loads `.bashrc`.
- **Command:**
  ```bash
  ssh bandit18@bandit.labs.overthewire.org -p 2220 "cat readme"
  ```

---

### Level 19 ➔ Level 20: Exploiting SetUID Binaries
- **Goal:** Use the `bandit20-do` binary to read the password owned by `bandit20`.
- **My Note:** The binary has the SetUID bit set (`-rwsr-x---`), meaning any command passed as an argument executes with `bandit20` privileges.
- **Command:**
  ```bash
  ./bandit20-do cat /etc/bandit_pass/bandit20
  ```

---

### Level 20 ➔ Level 21: SetUID Binaries & Background Netcat Listeners
- **Goal:** Make the SetUID `suconnect` binary connect to a local port serving the `bandit20` password.
- **My Note:** Started a background `nc` listener (`&`) on a free local port that outputs the current password upon connection, then pointed `./suconnect` to that port.
- **Commands:**
  ```bash
  cat /etc/bandit_pass/bandit20 | nc -l -p 4444 &
  ./suconnect 4444
  ```

---

### Level 21 ➔ Level 22: Scheduled `cron` Jobs
- **Goal:** Find the script that automatically runs in the background as `bandit22` and see where it saves the password.
- **My Note:** Linux uses the `cron` daemon to run scheduled tasks automatically. Looking inside `/etc/cron.d/`, there is a config file (`cronjob_bandit22`) that executes `/usr/bin/cronjob_bandit22.sh` every minute. Reading that script reveals it copies the password into a specific file inside `/tmp`, which is readable by anyone.
- **Commands:**
  ```bash
  ls -la /etc/cron.d/
  cat /etc/cron.d/cronjob_bandit22
  cat /usr/bin/cronjob_bandit22.sh
  cat /tmp/<target_filename>
  ```

---

### Level 22 ➔ Level 23: Reading Bash Scripts & MD5 Hashing
- **Goal:** Understand how the `cron` script dynamically generates its temporary filename using MD5 hashing and compute the same filename for `bandit23`.
- **My Note:** Inside `/usr/bin/cronjob_bandit23.sh`, the script grabs the current username (`myname=$(whoami)`) and calculates the MD5 hash of the string `"I am user $myname"` to name the output file in `/tmp`. Since `cron` runs it as `bandit23`, I generated the exact same MD5 hash locally in my terminal to find the path. Using `cut -d ' ' -f 1` trims the trailing dash from `md5sum`.
- **Commands:**
  ```bash
  cat /etc/cron.d/cronjob_bandit23
  cat /usr/bin/cronjob_bandit23.sh
  echo I am user bandit23 | md5sum | cut -d ' ' -f 1
  cat /tmp/<generated_md5_hash>
  ```

---

### Level 23 ➔ Level 24: Injecting a Custom Bash Script into `cron` Spool
- **Goal:** Write a custom shell script to grab the `bandit24` password, drop it into the `cron` execution directory, and wait for it to run.
- **My Note:** The script `/usr/bin/cronjob_bandit24.sh` runs every minute as `bandit24`, executes everything inside `/var/spool/bandit24/foo/`, and then deletes those files. I created an isolated temp directory with `mktemp -d`, set its permissions to `777` so `bandit24` could write to it, wrote a short script to redirect `/etc/bandit_pass/bandit24` into my folder, copied it to the spool directory, and waited 60 seconds.
- **Commands:**
  ```bash
  DIR=$(mktemp -d)
  chmod 777 "$DIR"
  cat << EOF > "$DIR/getpass.sh"
  #!/bin/bash
  cat /etc/bandit_pass/bandit24 > "$DIR/pw24"
  EOF
  chmod +x "$DIR/getpass.sh"
  cp "$DIR/getpass.sh" /var/spool/bandit24/foo/
  # Wait 60 seconds for cron execution, then:
  cat "$DIR/pw24"
  rm -rf "$DIR"
  ```

---

### Level 24 ➔ Level 25: Brute-Forcing a 4-Digit PIN over Localhost
- **Goal:** Find the correct 4-digit PIN (`0000`–`9999`) by sending it alongside the current password to a daemon listening on port `30002`.
- **My Note:** The service on `localhost:30002` expects `<bandit24_password> <PIN>` and stays open after wrong guesses. Instead of opening 10,000 separate `nc` connections, I used a Bash `for` loop to generate all 10,000 combinations at once and piped them through a single `nc` session, filtering out the noise with `grep -v`.
- **Command:**
  ```bash
  PW=$(cat /etc/bandit_pass/bandit24)
  for i in {0000..9999}; do
      echo "$PW $i"
  done | nc localhost 30002 | grep -v "Wrong!" | grep -v "I am the pincode checker"
  ```

---

### Level 25 ➔ Level 26: Escaping a Restricted `more` Shell via `vim`
- **Goal:** Authenticate as `bandit26` using `bandit26.sshkey` and break out of the restricted `more` login shell into `/bin/bash`.
- **My Note:** Because `localhost` SSH connections on the server are blocked, I copied the private key to my local machine via `scp` and locked permissions with `chmod 600`. The `bandit26` user runs `more` to print an ASCII banner and immediately disconnects. By zooming in the terminal font so the banner could not fit on screen, `more` paused at `--More--`, allowing me to press `v` to open `vim` and spawn a full Bash shell.
- **Commands:**
  ```bash
  scp -P 2220 bandit25@bandit.labs.overthewire.org:bandit26.sshkey ~/bandit26.key
  chmod 600 ~/bandit26.key
  ssh -i ~/bandit26.key bandit26@bandit.labs.overthewire.org -p 2220
  # At --More--, press 'v' to enter vim, then run:
  :set shell=/bin/bash
  :shell
  cat /etc/bandit_pass/bandit26
  ```

---

### Level 26 ➔ Level 27: Executing Commands via SetUID Binary (`bandit27-do`)
- **Goal:** Use the SetUID executable in the `bandit26` home directory to read the `bandit27` password.
- **My Note:** Once inside a proper Bash shell as `bandit26`, I passed `cat /etc/bandit_pass/bandit27` as an argument to `./bandit27-do`, which executes with `bandit27` privileges.
- **Command:**
  ```bash
  ./bandit27-do cat /etc/bandit_pass/bandit27
  ```

---

### Level 27 ➔ Level 28: Cloning a Git Repository over Custom SSH Port
- **Goal:** Clone the `bandit27-git` repository to your local machine and read the next password.
- **My Note:** Since server-side `localhost` SSH connections are disabled, I cloned the repository directly from my local Ubuntu machine using the full `ssh://` URL with port `2220`.
- **Commands:**
  ```bash
  git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo ~/bandit28-repo
  cat ~/bandit28-repo/README
  ```

---

### Level 28 ➔ Level 29: Inspecting Commit History with `git log`
- **Goal:** Recover a password that was deleted and replaced with asterisks in the latest commit.
- **My Note:** Opening `README` showed redacted text. Running `git log -p` displayed the full commit diff history, revealing the removed password line marked with `-`.
- **Command:**
  ```bash
  git log -p
  ```

---

### Level 29 ➔ Level 30: Switching Remote Git Branches
- **Goal:** Locate the password hidden on a non-default Git branch.
- **My Note:** The `master` branch stated no passwords were stored in production. Listing all branches with `git branch -a` revealed a remote `dev` branch containing the password.
- **Commands:**
  ```bash
  git branch -a
  git checkout dev
  cat README
  ```

---

### Level 30 ➔ Level 31: Extracting Data from Git Tags
- **Goal:** Find the password stored inside a Git tag.
- **My Note:** Both the repository files and branches were empty. Listing tags with `git tag` revealed a tag named `secret`, whose contents were printed with `git show`.
- **Commands:**
  ```bash
  git tag
  git show secret
  ```

---

### Level 31 ➔ Level 32: Bypassing `.gitignore` and Pushing to Remote
- **Goal:** Create `key.txt` containing `May I come in?`, commit it, and push it to `origin master` to receive the next password.
- **My Note:** The repository included a `.gitignore` rule blocking `*.txt` files. Used `git add -f` to force-stage `key.txt`, committed it, and pushed to `master`, which triggered a remote hook returning the `bandit32` password.
- **Commands:**
  ```bash
  echo "May I come in?" > key.txt
  git add -f key.txt
  git commit -m "add key.txt"
  git push origin master
  ```

---

### Level 32 ➔ Level 33: Escaping an Uppercase Restricted Shell via `$0`
- **Goal:** Break out of a custom shell that converts all alphabetic input to uppercase.
- **My Note:** Every standard command typed was converted to uppercase and failed (`not found`). Because special shell parameters like `$0` contain no letters, they remain unaffected and invoke `/bin/sh`.
- **Commands:**
  ```bash
  $0
  cat /etc/bandit_pass/bandit33
  ```

---

### Level 33 ➔ Level 34: Final Clear & Wargame Completion
- **Goal:** Authenticate as `bandit33` using the final password recovered from the restricted uppercase shell and verify game completion.
- **My Note:** Connected via SSH to `bandit33` and read `README.txt` in the home directory, which confirmed the completion of the last available level (`Congratulations on solving the last level of this game!`). There is no `bandit34` level yet, marking the end of the Bandit wargame.
- **Commands:**
  ```bash
  ssh bandit33@bandit.labs.overthewire.org -p 2220
  ls -la
  cat README.txt
  ```

---

## 💡 What I Learned - Key Takeaways

1. In Linux, special characters like `-`, spaces, and `.` always have special meanings to the shell and require escaping.
2. Piping (`|`) commands together (like `sort | uniq` or `strings | grep`) is where the real power of the CLI comes from.
3. Always redirect errors (`2>/dev/null`) when searching system-wide directories.
4. Writing down notes in a physical notebook while troubleshooting makes remembering the syntax much easier.
5. **Character Translation & ROT13 (`tr`):** Learned how classical substitution ciphers like ROT13 shift characters and how to reverse them using `tr 'A-Za-z' 'N-ZA-Mn-za-m'`.
6. **Working Safely in `/tmp`:** When you don't have write permissions in a directory, `/tmp` (combined with `mktemp -d`) is the standard isolated workspace for manipulating and unpacking files.
7. **Hex Dumps & Layered Decompression (`xxd`, `file`):** Learned how to convert raw hexadecimal dumps back into binary files using `xxd -r` and iteratively inspect file headers (`file`) to unpack multi-layered archives (`gzip`, `bzip2`, `tar`).
8. **SSH Key Hygiene & Transfers (`scp`, `chmod 600`):** Learned how to transfer private keys with `scp -P` and why SSH strictly requires `600` permissions (`rw-------`) before accepting an identity file.
9. **Network Sockets & Encryption (`nc`, `openssl`):** Practiced interacting with local TCP ports via `nc` and handling SSL/TLS-encrypted services using `openssl s_client -ign_eof`.
10. **Service Reconnaissance & Clean Extraction (`nmap`, `sed`):** Used `nmap -sV` to pinpoint SSL services across port ranges and `sed` to cleanly extract PEM/OpenSSH key blocks without copy-paste formatting errors.
11. **File Diffing & Non-Interactive SSH (`diff`, `ssh "..."`):** Used `diff` to isolate single-line file changes and passed remote commands directly through `ssh` to bypass `.bashrc` auto-logout traps.
12. **Privilege Execution & Background Jobs (`SetUID`, `&`):** Understood how SetUID binaries (`-rwsr-x---`) execute with owner privileges and how to pair background `nc -l` listeners (`&`) with local client binaries.
13. **Cron Jobs & Privilege Abuse (`/etc/cron.d/`):** Learned how scheduled tasks run automatically in the background and how misconfigured permissions on scripts or spool directories allow privilege escalation.
14. **Bash Loops & Single-Session Brute-Forcing:** Learned how to combine `for` loops with `netcat` (`nc`) over a single pipe to test thousands of combinations quickly without connection overhead.
15. **Restricted Shell Escapes (`more`, `vim`, `$0`):** Learned how terminal pagers pause on small viewports, how editors like `vim` can spawn subshells (`:shell`), and how positional shell parameters (`$0`) bypass character-case restrictions.
16. **Git Forensics & Source Control Hygiene (`git log -p`, `branch`, `tag`, `.gitignore`):** Learned that sensitive data committed to Git persists in commit history, secondary branches, and tags even after deletion, and how `-f` overrides `.gitignore` rules.
17. **End-to-End Linux CLI Milestone:** Completed all 34 levels (0–33) of OverTheWire: Bandit, building a solid command-line foundation for SOC analysis and cybersecurity labs.
