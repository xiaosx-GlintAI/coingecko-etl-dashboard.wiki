Welcome to the coingecko-etl-dashboard wiki!

Note insights and knowledge gained during the development process.

1. Git with cmd from local folder
# go to local folder
cd folder_url

# Initialize Git
git init

# Add remote origin (replace YOUR_USERNAME and REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# fix issue "fatal: cannot use\gitignore_global.txt as an exclude file"
git config --global --unset core.excludesfile

# list files
git add .

# Configure Github account
git config --global user.email "you@example.com"
git config --global user.name "Your Name"

# Commit
git commit -m "Initial commit"

# Push to GitHub
git branch -M main
git push -u origin main

Notes: 
The following 2 lines will pop up, enter user's name and Github Personal Access Token (PAT)
Username for 'https://github.com':
Password for 'https://xiaosx-GlintAI@github.com': Paste classic token (not shown after pasting, directly press Enter)