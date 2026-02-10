# This is a gathering of basic python scripts and a rudimentary folder and file structure meant to function as a heuristic aid for when I start to work on an actual project.

# Things to keep in mind for the following projects: 
# Create immediately (day 1 of a project)
• README.md (even if it’s short)
• src/ (even if it’s empty)
• data/raw/ and data/processed/
• outputs/figures/

# Create when needed
• outputs/tables/ (if you export tables)
• notebooks/ (if you want to separate notebooks)
• tests/ (if you write tests)
• docs/ (if documentation grows)

# How to:
Windows (PowerShell)
# go to a place you keep class work
cd $HOME
mkdir coding-humanities\projects\project_name
cd coding-humanities\projects\project_name
# folders for your project
mkdir data\raw
mkdir data\processed
mkdir src
mkdir outputs\figures
# create empty "starter" files (you will edit these)
ni README.md -ItemType File
ni requirements.txt -ItemType File
ni .gitignore -ItemType File
# add a minimal .gitignore (append lines)
".venv/‘n__pycache__/‘n.DS_Store" | Out-File -Append -Encoding utf8 .gitignore