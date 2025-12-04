# Log Archive Tool
A simple CLI tool to archive log files by compressing them into a `tar.gz` file with a timestamp.

# Features
- Compresses logs into a .tar.gz archive
- Generates timestamped archive filenames
- Stores archives inside an automatic `archives/` folder
- Records archive activity into `archive.log`

# Usage
1. Make the script executable:
   
   ```bash
   chmod +x log-archive.sh
   ```
   
2. Run the script:

   ```bash
   ./log-archive.sh <path-log>
   ```
   Example:

   ```bash
   ./log-archive.sh /var/log
   ```
