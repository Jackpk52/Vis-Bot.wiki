Welcome to the Vis-Bot wiki!## README.md
```markdown
# Sprite Bot 🎭

A Discord bot for roleplaying that creates character dialogue images with sprites and textboxes.

## Features

- Register characters with custom sprites and textboxes
- Create dialogue images with character sprites and text
- Simple slash commands for easy use
- Image manipulation with proper compositing

## Commands

- `/textboxregister` - Register a new character with sprite and textbox
- `/textboxedit` - Edit an existing character's images
- `/textboxremove` - Remove a character
- `/say` - Make a character speak (creates dialogue image)
- `/textboxlist` - List all registered characters

## Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/sprite-bot.git
   cd sprite-bot
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment**
   - Create a `.env` file
   - Add your Discord bot token:
     ```env
     DISCORD_TOKEN=your_bot_token_here
     ```

4. **Deploy slash commands** (one-time setup)
   ```bash
   python deploy-commands.py
   ```

5. **Run the bot**
   ```bash
   python main.py
   ```

## Project Structure

```
sprite-bot/
├── main.py                 # Main bot file
├── deploy-commands.py      # Slash command deployment
├── requirements.txt        # Python dependencies
├── .env                   # Environment variables
├── textbox_data.json      # Character data storage
└── commands/              # Command modules
    ├── register.py
    ├── edit.py
    ├── remove.py
    ├── say.py
    └── list.py
```

## Contributing

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before contributing.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.
```

## CODE_OF_CONDUCT.md
```markdown
# Contributor Covenant Code of Conduct

## Our Pledge

We as members, contributors, and leaders pledge to make participation in our
community a harassment-free experience for everyone, regardless of age, body
size, visible or invisible disability, ethnicity, sex characteristics, gender
identity and expression, level of experience, education, socio-economic status,
nationality, personal appearance, race, religion, or sexual identity
and orientation.

## Our Standards

Examples of behavior that contributes to a positive environment:

* Using welcoming and inclusive language
* Being respectful of differing viewpoints and experiences
* Gracefully accepting constructive criticism
* Focusing on what is best for the community
* Showing empathy towards other community members

Examples of unacceptable behavior:

* The use of sexualized language or imagery and unwelcome sexual attention
* Trolling, insulting/derogatory comments, and personal or political attacks
* Public or private harassment
* Publishing others' private information without explicit permission
* Other conduct which could reasonably be considered inappropriate

## Enforcement Responsibilities

Project maintainers are responsible for clarifying and enforcing our standards of
acceptable behavior and will take appropriate and fair corrective action in
response to any behavior that they deem inappropriate, threatening, offensive,
or harmful.

## Scope

This Code of Conduct applies within all community spaces, and also applies when
an individual is officially representing the community in public spaces.

## Enforcement

Instances of abusive, harassing, or otherwise unacceptable behavior may be
reported to the project maintainers. All complaints will be reviewed and
investigated promptly and fairly.

## Attribution

This Code of Conduct is adapted from the [Contributor Covenant][homepage],
version 2.0, available at
https://www.contributor-covenant.org/version/2/0/code_of_conduct.html.
```

## LICENSE
```text
MIT License

Copyright (c) 2024 Sprite Bot

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Additional files you might want:

### .gitignore
```gitignore
# Environment
.env
.env.local
.env.production

# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# Data
textbox_data.json
```

### CONTRIBUTING.md
```markdown
# Contributing to Sprite Bot

We love your input! We want to make contributing as easy and transparent as possible.

## Development Setup

1. Fork the repo and create your branch from `main`
2. Install dependencies: `pip install -r requirements.txt`
3. Make your changes
4. Test your changes thoroughly
5. Ensure your code follows the existing style

## Pull Request Process

1. Update the README.md with details of changes if needed
2. Update the documentation if you change commands
3. The PR will be merged once you have the sign-off of maintainers

## Code Style

- Use meaningful variable names
- Comment complex logic
- Follow existing code formatting
- Test all commands before submitting
```

Your bot is now open-source ready! 🚀