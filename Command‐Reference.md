text

## Command-Reference.md
```markdown
# Command Reference

## 📋 All Commands

### `/textboxregister`
Register a new character with sprite and textbox.

**Usage:**
/textboxregister

text
Then fill in the modal with:
- **Character Name**: The name of your character
- **Textbox Image URL**: Direct URL to textbox image
- **Sprite Image URL**: Direct URL to character sprite

**Notes:**
- Images must be direct URLs (ending in .png, .jpg, etc.)
- Recommended image size: 500x200px for textboxes, 400x400px for sprites

### `/textboxedit <name>`
Edit an existing character's images.

**Parameters:**
- `name`: The character name to edit

**Usage:**
/textboxedit "Kaka"

text

### `/textboxremove <name>`
Remove a character from the bot.

**Parameters:**
- `name`: The character name to remove

**Usage:**
/textboxremove "Kaka"

text

### `/say <name> <message>`
Make a character speak - creates a dialogue image.

**Parameters:**
- `name`: Character name
- `message`: What the character says

**Usage:**
/say "Kaka" "Hello world!"

text

### `/textboxlist`
List all registered characters in the server.

**Usage:**
/textboxlist

text

## 🖼️ Image Requirements

### Textbox Images
- Format: PNG (transparency supported)
- Size: 600x200px recommended
- Content: Should have space for text

### Sprite Images
- Format: PNG (transparency recommended)
- Size: 400x400px recommended
- Content: Character artwork

## 🔗 Getting Image URLs

1. Upload images to Discord (temporary)
2. Use image hosting services like:
   - Imgur
   - imgbb
   - Discord CDN (right-click → Copy Link)
Tutorials.md
markdown
# Tutorials

## 🎯 Basic Usage Tutorial

### Step 1: Register Your First Character

1. **Prepare your images**
   - Find or create a textbox image
   - Find or create a character sprite
   - Upload them to an image host

2. **Register the character**
/textboxregister

text
- Name: "Kaka"
- Textbox URL: `https://example.com/textbox.png`
- Sprite URL: `https://example.com/sprite.png`

3. **Test it out**
/say "Kaka" "Hello everyone!"

text

### Step 2: Creating Dialogue Scenes

Create back-and-forth conversations:
/say "Kaka" "I think we should explore the forest."
/say "Vie Bot" "But it looks dangerous in there!"
/say "Kaka" "Don't worry, I'll protect you!"