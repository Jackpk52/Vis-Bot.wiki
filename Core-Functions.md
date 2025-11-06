Core Functions
load_data()
Loads character data from JSON file.

Returns: dict - Character data

save_data(data)
Saves character data to JSON file.

Parameters:

data (dict): Character data to save

download_image(url)
Asynchronously downloads image from URL.

Parameters:

url (str): Image URL

Returns: bytes - Image data

🖼️ Image Processing
Composite Creation
The bot uses PIL (Pillow) for image manipulation:

Download both sprite and textbox

Resize sprite to fit (400px max)

Create canvas combining both images

Draw text on the composite

Save and send result

Text Rendering
Font fallback: Arial → system default

Text wrapping: 30 characters per line

Positioning: Automatic based on image sizes

🔌 Extension Points
Adding New Commands
Create new files in commands/ directory:

python
import discord
from discord import app_commands
from discord.ext import commands

class NewCommand(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @app_commands.command(name="newcommand", description="Description")
    async def newcommand(self, interaction: discord.Interaction):
        # Command logic here
        pass

async def setup(bot):
    await bot.add_cog(NewCommand(bot))
Modifying Image Processing
Edit commands/say.py:

python
# Change sprite size
sprite.thumbnail((500, 500), Image.Resampling.LANCZOS)

# Modify text positioning
text_start_x = sprite.width + 30
📊 Bot Events
on_ready()
Called when bot connects to Discord.

on_app_command_error()
Handles slash command errors.

on_command_error()
Handles prefix command errors.

text

## Contributing-Guide.md
```markdown
# Contributing Guide

## 🛠️ Development Setup

### 1. Fork and Clone
```bash
git clone https://github.com/yourusername/sprite-bot.git
cd sprite-bot
python -m venv venv
source venv/bin/activate  # Linux/Mac
# OR
venv\Scripts\activate    # Windows
2. Install Dependencies
bash
pip install -r requirements.txt
pip install -e .  # Install in development mode
3. Create Test Bot
Create a test Discord server

Make a development bot application

Use test token in .env

🎯 Contribution Areas
Good First Issues
Documentation improvements

Bug fixes

Command aliases

Error message enhancements

Feature Development
New image filters

Additional text formatting

Batch operations

Template systems

Code Quality
Type hints

Test coverage

Performance optimization

Code refactoring

📝 Pull Request Process
Create a branch:

bash
git checkout -b feature/amazing-feature
Make your changes

Follow existing code style

Add comments for complex logic

Update documentation

Test thoroughly

Test all affected commands

Verify image generation works

Check error handling

Submit PR

Clear description of changes

Reference related issues

Update CHANGELOG if needed

🧪 Testing
Manual Testing Checklist
All commands work

Image generation successful

Error handling appropriate

No data corruption

Automated Testing
bash
# Run basic tests
python -m pytest tests/

# Check code style
flake8 commands/ main.py
📚 Code Style
Python Guidelines
Use f-strings over format()

Type hints for function signatures

Docstrings for public functions

4-space indentation

Discord.py Patterns
Use app_commands for slash commands

Proper error handling with embeds

Defer responses for long operations

🐛 Issue Reporting
When reporting bugs, include:

Discord.py version

Python version

Error logs

Steps to reproduce

Expected vs actual behavior

❓ Questions?
Check existing issues and PRs

Join our Discord server (if available)

Contact maintainers

text

This gives you a complete GitHub Wiki with comprehensive documentation for your open-source Sprite Bot! 🚀