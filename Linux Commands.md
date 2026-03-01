# Linux Commands — Practical Guide

A hands-on reference of Linux commands organized by the real problem they solve. Every command here has been used in real project work.

---

## 1. Creating Directory Structure

**Problem:** You need to scaffold a full folder structure in one shot instead of running `mkdir` ten times.

```bash
mkdir -p src/app/Pages/{HomePage,Footer,ABout,Header,Contact}
```

`-p` creates all parent folders automatically. The `{}` curly braces let you create multiple sibling folders in one command. Without this you'd have to run `mkdir` for every single folder.

---

## 2. Viewing Directory Structure

**Problem:** You want to see the full tree of all folders and files inside a directory without opening a file explorer.

```bash
ls -R src
```

`-R` stands for recursive — it drills into every subfolder and lists everything. Useful for verifying your folder structure was created correctly.

---

## 3. Creating Files Inside Multiple Subdirectories

**Problem:** You have 5 folders and need the same file (like `page.jsx`) created inside each one. Doing it manually is slow and error-prone.

```bash
ls src/app/Pages | xargs -I {} touch src/app/Pages/{}/page.jsx
```

`ls` lists all folder names, `xargs -I {}` takes each name and replaces `{}` in the command, so `touch` runs once per folder. Creates all files in one line.

---

## 4. Deleting Files Inside Multiple Subdirectories

**Problem:** You created the wrong file inside all your subdirectories and need to remove it from every folder at once.

```bash
ls src/app/Pages | xargs -I {} rm src/app/Pages/{}/page.jsx
```

Same pattern as creating files but with `rm`. Removes the target file from every subfolder in one command instead of navigating into each folder manually.

---

## 5. Reading Top or Bottom of a File

**Problem:** A log file has 10,000 lines and you only want to see the first or last 100 lines without opening the whole thing.

```bash
# View first 100 lines
head -n 100 filename.log

# View last 100 lines
tail -n 100 filename.log
```

`head` reads from the top — useful for checking file structure or headers. `tail` reads from the bottom — useful for checking the latest logs or errors. `-n` controls how many lines you see.

---

## 6. Finding Files by Name or Type

**Problem:** You know a file exists somewhere deep in your project but you don't know exactly where it is.

```bash
# Find a specific file by name
find ./src -name "page.jsx"

# Find all JS files anywhere
find . -type f -name "*.js"

# Find a specific directory by name
find . -type d -name "app"
```

`find` recursively searches from the path you give it. `-type f` means files only, `-type d` means directories only. The `*` wildcard matches any filename with that extension. Gives you the full path to every match.

---

## 7. Checking Open Ports and Network Connections

**Problem:** You want to know which ports are open on your machine, or verify your server is actually listening on the right port.

```bash
ss -tuln
```

`-t` shows TCP, `-u` shows UDP, `-l` shows only listening ports, `-n` shows port numbers instead of service names. Use this to confirm your app is running on port 3000 or check if something is already using a port you need.

---

## 8. Sorting Process Output

**Problem:** You want to find which processes are consuming the most memory or CPU, sorted from lowest to highest or reversed.

```bash
# Sort by 4th column (memory) ascending
ps aux | sort -k4

# Sort by 4th column descending (highest first)
ps aux | sort -k4 -r
```

`sort -k4` targets the 4th column specifically. `-r` reverses the order so the heaviest processes appear at the top. Useful for spotting memory leaks or runaway processes.

---

## 9. Filtering Duplicate Lines

**Problem:** Your process list or log output has repeated entries and you want to see only unique lines.

```bash
ps aux | uniq
```

`uniq` removes consecutive duplicate lines from output. Pair it with `sort` first for best results since `uniq` only removes adjacent duplicates.

```bash
# Sort first so all duplicates are adjacent, then deduplicate
ps aux | sort | uniq
```

---

## 10. Running Commands on Every File Found

**Problem:** You need to perform an action (like read, copy, or delete) on every file that matches a search — not just find them.

```bash
# Print contents of every yaml file found
find ./myapp -type f -name "*.yaml" -exec cat {} \;

# Same thing using xargs (faster for large results)
find ./myapp -type f -name "*.yaml" | xargs -I {} cat {}

# Delete all node_modules folders recursively
find ./myapp -type d -name "node_modules" | xargs -I {} rm -r {}
```

`-exec {} \;` runs your command once per file found. `xargs` is more efficient for large numbers of files. The `{}` is a placeholder that gets replaced with each file path. The `node_modules` example is a real use case — cleaning up before deployment or zipping a project.

---

## 11. Copying Files with Exact Structure

**Problem:** You need to move your project to another location (like Windows from WSL) while keeping the full folder structure intact.

```bash
# rsync — only copies changed files on repeat runs
rsync -r myapp/ "../../mnt/c/Users/UA/Desktop/Workers Deployment"

# cp — copies everything every time
cp -r myapp "../../mnt/c/Users/UA/Desktop/Workers Deployment"
```

Use `rsync` when you'll be syncing repeatedly — it skips files that haven't changed, saving time on large projects. Use `cp` for a simple one-time copy. Both handle spaces in paths when wrapped in quotes. The trailing `/` on `rsync` copies the contents into the destination rather than creating a nested folder.

---

## Quick Reference Table

| Problem | Command |
|---------|---------|
| Create nested folders at once | `mkdir -p src/{A,B,C}` |
| View full folder tree | `ls -R src` |
| Create same file in all subfolders | `ls folder \| xargs -I {} touch folder/{}/file.js` |
| Delete same file from all subfolders | `ls folder \| xargs -I {} rm folder/{}/file.js` |
| See first N lines of file | `head -n 100 file.log` |
| See last N lines of file | `tail -n 100 file.log` |
| Find file by name | `find . -type f -name "*.jsx"` |
| Find folder by name | `find . -type d -name "app"` |
| Check open ports | `ss -tuln` |
| Sort processes by memory | `ps aux \| sort -k4 -r` |
| Remove duplicate lines | `sort file \| uniq` |
| Run command on every found file | `find . -name "*.yaml" \| xargs -I {} cat {}` |
| Sync folder keeping structure | `rsync -r src/ destination/` |
| Copy folder with structure | `cp -r src/ destination/` |

---

> **Pro Tip:** The real power of Linux is chaining these commands together with `|` (pipe). Output of one command becomes input of the next, letting you build powerful one-liners that would take a full script in other environments.