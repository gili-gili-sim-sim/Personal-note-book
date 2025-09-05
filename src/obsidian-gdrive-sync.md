_We will first install and configure a drive client (rclone) to clone the required shared folder to be used as a vault in our local directory._

---
## RClone Setup Guide for Google Drive Shared Folder

### Step 1: Install RClone

#### Ubuntu/Debian:

```bash
sudo apt update
sudo apt install rclone
```


### Step 2: Configure Google Drive Access

Run the configuration wizard:

```bash
rclone config
```

Follow these steps in the wizard:

1. Choose `n` for new remote
2. Name it (e.g., `gdrive`)
3. Choose `drive` (Google Drive)
4. Leave `client_id` and `client_secret` blank (press Enter)
5. Choose `1` for full access scope
6. Leave `root_folder_id` blank
7. Leave `service_account_file` blank
8. Choose `n` for advanced config
9. Choose `y` to auto-config (this opens browser)
10. Log into your Google account and authorize
11. Choose `n` for team drive
12. Choose `y` to confirm and `q` to quit

### Step 3: Find Your Shared Folder

List shared folders to find the exact name:

```bash
rclone lsd gdrive: --drive-shared-with-me
```

This shows all folders shared with you. Note the exact folder name.

### Step 4: Create Local Directory

Create a local directory for your Obsidian vault:

```bash
mkdir ~/Documents/shared-obsidian-vault
```

### Step 5: Initial Sync (Download)

Copy the shared folder to your local directory:

```bash
rclone copy "gdrive:Padhna_Likhna_Across" ~/Documents/shared-obsidian-vault --drive-shared-with-me -v
```

Replace `YOUR_SHARED_FOLDER_NAME` with the exact folder name from Step 3.

### Step 6: Open in Obsidian

1. Open Obsidian
2. Click "Open folder as vault"
3. Select `~/Documents/shared-obsidian-vault`
4. Your vault should now work properly

### Step 7: Sync Changes Back

After making changes in Obsidian, sync back to Google Drive:

```bash
rclone sync ~/Documents/shared-obsidian-vault "gdrive:YOUR_SHARED_FOLDER_NAME" --drive-shared-with-me -v
```

### Step 8: Create Sync Command aliases
#### A. Create permanent aliases for manual sync:

Add these to your `.bashrc` file:

bash

```bash
# Add the aliases to your .bashrc
cat >> ~/.bashrc << 'EOF'

# Obsidian Vault Sync Aliases
alias ovault-push='rclone sync ~/Documents/shared-obsidian-vault gdrive:Padhna_Likhna_Across --drive-shared-with-me -v --exclude ".obsidian/workspace*.json" --exclude ".obsidian/graph.json" --max-delete 5'
alias ovault-pull='rclone sync gdrive:Padhna_Likhna_Across ~/Documents/shared-obsidian-vault --drive-shared-with-me -v --exclude ".obsidian/workspace*.json" --exclude ".obsidian/graph.json" --max-delete 5'
alias ovault-push-safe='rclone sync ~/Documents/shared-obsidian-vault gdrive:Padhna_Likhna_Across --drive-shared-with-me --dry-run -v --exclude ".obsidian/workspace*.json" --exclude ".obsidian/graph.json"'
alias ovault-pull-safe='rclone sync gdrive:Padhna_Likhna_Across ~/Documents/shared-obsidian-vault --drive-shared-with-me --dry-run -v --exclude ".obsidian/workspace*.json" --exclude ".obsidian/graph.json"'
alias ovault-check='rclone check ~/Documents/shared-obsidian-vault gdrive:Padhna_Likhna_Across --drive-shared-with-me'
alias ovault-copy-up='rclone copy ~/Documents/shared-obsidian-vault gdrive:Padhna_Likhna_Across --drive-shared-with-me -v --update --exclude ".obsidian/workspace*.json" --exclude ".obsidian/graph.json"'
alias ovault-copy-down='rclone copy gdrive:Padhna_Likhna_Across ~/Documents/shared-obsidian-vault --drive-shared-with-me -v --update --exclude ".obsidian/workspace*.json" --exclude ".obsidian/graph.json"'
alias ovault-status='echo "=== LOCAL FILES ===" && find ~/Documents/shared-obsidian-vault -name "*.md" -mtime -1 | head -5 && echo "=== CHECKING REMOTE ===" && rclone lsl gdrive:Padhna_Likhna_Across --drive-shared-with-me --include "*.md" | tail -5'

EOF
```

#### B. Reload your bash configuration:

bash

```bash
source ~/.bashrc
```

#### C. Here's what each alias does:

- **`ovault-push`** - Upload all local changes to Google Drive (including deletions)
- **`ovault-pull`** - Download all remote changes to local (including deletions)
- **`ovault-push-safe`** - Preview what would be uploaded (dry-run)
- **`ovault-pull-safe`** - Preview what would be downloaded (dry-run)
- **`ovault-check`** - Compare local vs remote files (shows differences)
- **`ovault-copy-up`** - Upload only newer local files (no deletions)
- **`ovault-copy-down`** - Download only newer remote files (no deletions)
- **`ovault-status`** - Quick status of recent local and remote files

#### D. Usage examples:

bash

```bash
# Quick check what's different
ovault-check

# See what would happen before pushing
ovault-push-safe

# Push your changes
ovault-push

# Pull remote changes
ovault-pull

# Safe copy (no deletions) if you're unsure
ovault-copy-up    # Upload newer files only
ovault-copy-down  # Download newer files only

```

Additionally,
```bash
notify-send "Cristiano Ronaldo" "Virat Kohli is the GOAT gOaT GoAt"
```
---

Next Steps :
 1. Check wiki\\[Need for Rclone on Linux](rclone-linux.md) 
 2. [Install and Configure Dropbox](install-configure-dropbox.md) for native windows onedrive/gdrive like experience.
