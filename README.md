# 5.3 🧪 Lab Instructions — Managing File Permissions and Ownership

---

>💬 \*\*Tip:\*\* Paste this study guide into ChatGPT and ask for \*\*more instructions\*\* by specifying:  
>- “Provide step-by-step lab instructions for this objective.”  
>- “Include which Linux distro to use (Debian/Ubuntu or RHEL/Fedora).”  
>- “Show examples of installing, verifying, and managing desktop and server applications.”  
>- “Include minimal command-line practice for package management and development tools.”  
>- “Focus only on what is most important for passing the LPI Linux Essentials exam.”  

>This will prompt ChatGPT to give \*\*practical, exam-focused lab steps\*\* for each section.

---

**Objective:** Practice viewing, modifying, and understanding file and directory permissions, ownership, and special permissions on Linux.

---

### Instructions

1. **📂 Inspect file permissions and ownership**  
   - Open the terminal.  
   - List detailed file information: `ls -l`  
   - Include hidden files: `ls -la`  
   - ✅ Observe the columns: permissions, owner, group, size, and timestamp.

2. **🔐 Modify file permissions using symbolic notation**  
   - Add execute permission for the file owner: `chmod u+x script.sh`  
   - Remove write permission for the group: `chmod g-w file.txt`  
   - Add read permission for others: `chmod o+r file.txt`  
   - 🔍 Verify changes with `ls -l`.

3. **🔢 Modify file permissions using numeric (octal) notation**  
   - Set permissions to rwxr-xr--: `chmod 754 file.txt`  
   - Set permissions to read-only for everyone: `chmod 444 file.txt`  
   - ✅ Check permissions with `ls -l` to confirm.

4. **👤 Change file ownership**  
   - Change the owner of a file: `sudo chown alice file.txt`  
   - Change both owner and group: `sudo chown alice:developers file.txt`  
   - 🔍 Verify with `ls -l`.

5. **💡 Experiment with special permissions**  
   - Set **setuid** on an executable: `sudo chmod u+s script.sh`  
   - Set **setgid** on a directory: `sudo chmod g+s shared_dir`  
   - Set **sticky bit** on a directory: `sudo chmod +t shared_dir`  
   - 🔍 Check effects with `ls -l` and create test files if needed.

6. **📄 Practice tasks**  
   - Create a few test files and directories.  
   - Change permissions using both symbolic and numeric notation.  
   - Change ownership for different users and groups (use `sudo`).  
   - Apply special permissions and observe their behavior.  
   - Use `ls -l` after each command to verify the result.  

**Tip:** ⏱️ Always check permissions and ownership after changes. Understanding the output of `ls -l` is critical for the exam.
