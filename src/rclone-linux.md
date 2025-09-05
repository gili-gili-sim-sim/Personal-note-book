One might question the need for such a setup and why can't one simply add an account via Ubuntu Settings and follow the same as in Windows.
However in windows too the Remote folder is cloned as a local directory and changes are pushed routinely as and when made.
## Why Ubuntu Settings + Google Drive ≠ Windows Experience

**Windows Google Drive (or OneDrive):**

- Creates a **true local mirror** (like `C:\Users\YourName\Google Drive\`)
- Files are **always stored locally** and sync bidirectionally
- Applications work with actual local files
- Changes sync automatically in the background

**Ubuntu Settings "Online Accounts":**

- Only provides **GVFS (virtual filesystem) access**
- Files are **streamed/cached**, not permanently local
- Shows up in file manager but apps like Obsidian can't reliably work with virtual mounts
- No true bidirectional sync - just remote access

## The Problem with Virtual Mounts

When you add Google Drive via Ubuntu Settings, you get:

```
/run/user/1000/gvfs/google-drive:host=drive.google.com,user=your@email.com/
```

This is a **virtual mount** where:

- Files aren't actually stored locally
- Apps like Obsidian have issues with file watching/indexing
- No offline access
- Unreliable for real-time editing

## What We Actually Need (Windows-like behavior)

```
~/Documents/shared-obsidian-vault/  ← Real local files
    ↕ (automatic sync)
Google Drive Cloud ← Remote storage
```

## Ubuntu's Missing Piece

Ubuntu lacks a **native Google Drive sync client** like Windows has. That's why we need:

- **rclone** = Acts as the sync engine
- **inotify** = Watches for file changes (like Windows file system events)
- **systemd service** = Runs sync in background (like Windows services)

## Alternative Solutions That Would Work

1. **Insync** (paid) - Provides true Windows-like Google Drive sync
2. **Dropbox** - Has native Linux client with local sync
3. **OneDrive** (via unofficial clients) - Some third-party solutions exist

We however ==are not== using a background sync services and are ==manually== pushing changes via terminal.

For background sync service:
```bash
#!/bin/bash

VAULT_PATH="$HOME/Documents/shared-obsidian-vault"
GDRIVE_PATH="gdrive:Padhna_Likhna_Across"
LOG_FILE="$HOME/.local/share/obsidian-sync.log"

# Logging function
log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S'): $1" >> "$LOG_FILE"
}

# Check if Obsidian is running
is_obsidian_running() {
    pgrep -f "obsidian\|Obsidian" > /dev/null 2>&1
}

# Bidirectional sync with conflict handling
sync_bidirectional() {
    log "🔄 Starting bidirectional sync..."
    
    # First, download any remote changes (but don't overwrite newer local files)
    log "📥 Checking for remote changes..."
    if rclone copy "$GDRIVE_PATH" "$VAULT_PATH" --drive-shared-with-me --update --quiet --fast-list --exclude ".obsidian/workspace*.json" --exclude ".obsidian/graph.json"; then
        log "✅ Remote changes downloaded"
    else
        log "⚠️ Some remote files couldn't be downloaded (might be normal)"
    fi
    
    # Then, upload local changes (but be gentle with deletions)
    log "📤 Uploading local changes..."
    if rclone copy "$VAULT_PATH" "$GDRIVE_PATH" --drive-shared-with-me --update --quiet --fast-list --exclude ".obsidian/workspace*.json" --exclude ".obsidian/graph.json"; then
        log "✅ Local changes uploaded"
        notify-send "📤 Obsidian" "Changes synced to cloud" -t 1500 2>/dev/null || true
    else
        log "❌ Upload had some errors (check permissions)"
        notify-send "⚠️ Obsidian" "Sync completed with warnings" -t 3000 2>/dev/null || true
    fi
    
    # Handle deletions more carefully - only for markdown files
    log "🗑️ Syncing deletions for content files..."
    rclone sync "$VAULT_PATH" "$GDRIVE_PATH" --drive-shared-with-me --quiet --fast-list \
        --include "*.md" --include "*.txt" --include "*.pdf" --include "*.png" --include "*.jpg" \
        --exclude ".obsidian/**" --max-delete 5 2>/dev/null || true
}

# Quick upload of recent changes only
sync_up_quick() {
    log "📤 Quick upload of recent changes..."
    if rclone copy "$VAULT_PATH" "$GDRIVE_PATH" --drive-shared-with-me --quiet --fast-list --exclude ".obsidian/workspace*.json" --exclude ".obsidian/graph.json" --max-age 1h; then
        log "✅ Quick upload successful"
    else
        log "⚠️ Quick upload had some issues"
    fi
}

# Download only recent remote changes
sync_down_quick() {
    log "📥 Quick download of recent changes..."
    if rclone copy "$GDRIVE_PATH" "$VAULT_PATH" --drive-shared-with-me --update --quiet --fast-list --exclude ".obsidian/workspace*.json" --exclude ".obsidian/graph.json" --max-age 6h; then
        log "✅ Quick download successful"
    else
        log "⚠️ Quick download had some issues"
    fi
}

log "🔄 Obsidian Auto-Sync started (improved version)"

# Main sync loop
OBSIDIAN_WAS_RUNNING=false
LAST_FULL_SYNC=0
LAST_QUICK_SYNC=0

while true; do
    CURRENT_TIME=$(date +%s)
    
    if is_obsidian_running; then
        # Obsidian is running
        if [ "$OBSIDIAN_WAS_RUNNING" = false ]; then
            log "🟢 Obsidian started - performing initial sync"
            sync_bidirectional  # Full sync when starting
            OBSIDIAN_WAS_RUNNING=true
            LAST_FULL_SYNC=$CURRENT_TIME
        fi
        
        # Quick sync every 2 minutes when Obsidian is active
        if [ $((CURRENT_TIME - LAST_QUICK_SYNC)) -ge 120 ]; then
            sync_up_quick
            LAST_QUICK_SYNC=$CURRENT_TIME
        fi
        
        # Full bidirectional sync every 10 minutes
        if [ $((CURRENT_TIME - LAST_FULL_SYNC)) -ge 600 ]; then
            sync_bidirectional
            LAST_FULL_SYNC=$CURRENT_TIME
        fi
        
        # Check for file changes with inotify if available
        if command -v inotifywait >/dev/null 2>&1; then
            timeout 5 inotifywait -q -r -e modify,create,delete,move "$VAULT_PATH" \
                --exclude '\.obsidian/(workspace|workspace-mobile|graph)\.json$' 2>/dev/null
            if [ $? -eq 0 ]; then
                log "📝 File changes detected"
                sleep 3  # Debounce to let file operations complete
                sync_up_quick
                LAST_QUICK_SYNC=$CURRENT_TIME
            fi
        fi
        
    else
        # Obsidian is not running
        if [ "$OBSIDIAN_WAS_RUNNING" = true ]; then
            log "🔴 Obsidian stopped - performing final sync"
            sync_bidirectional  # Full sync when stopping
            OBSIDIAN_WAS_RUNNING=false
        fi
        
        # When idle, full sync every 15 minutes
        if [ $((CURRENT_TIME - LAST_FULL_SYNC)) -ge 900 ]; then
            sync_bidirectional
            LAST_FULL_SYNC=$CURRENT_TIME
        fi
        
        sleep 30  # Less frequent checking when Obsidian isn't running
    fi
    
    sleep 5
done
```
