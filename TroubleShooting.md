# Troubleshooting

## ❌ Common Issues and Solutions

### "Character not found!"
**Problem:** The bot can't find your character.

**Solutions:**
- Check spelling (case-sensitive)
- Use `/textboxlist` to see registered characters
- Ensure you're the character owner

### "Error creating image"
**Problem:** The bot fails to generate the dialogue image.

**Solutions:**
- Check image URLs are direct links
- Ensure images are accessible (not private)
- Verify image formats (PNG, JPG supported)

### "Not your character!"
**Problem:** You can't edit/remove a character.

**Solutions:**
- Only the original creator can modify characters
- Ask the owner to make changes
- Register your own version

### Slash commands not appearing
**Problem:** Commands don't show up in Discord.

**Solutions:**
- Run `python deploy-commands.py`
- Wait up to 1 hour for global command sync
- Reinvite the bot with correct permissions

### Images not loading
**Problem:** Character images appear broken.

**Solutions:**
- Re-upload images to a reliable host
- Use Discord CDN for testing
- Check URL ends with .png/.jpg

## 🔧 Technical Issues

### Bot won't start
**Check:**
- `.env` file exists with correct token
- Dependencies installed: `pip install -r requirements.txt`
- Python version 3.8+

### Permission errors
**Ensure bot has:**
- Send Messages
- Attach Files
- Use Slash Commands

### Data loss
**Prevention:**
- Regular backups of `textbox_data.json`
- Don't modify the JSON file manually while bot is running

## 📞 Getting Further Help

If you're still having issues:

1. Check the [GitHub Issues](https://github.com/Jackpk52/Vis-bot/issues)
2. Create a new issue with:
   - Error messages
   - Steps to reproduce
   - Your setup details