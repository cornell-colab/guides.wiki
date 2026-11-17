## Git Setup

In order to edit the Guides site locally, you can either create and edit a Markdown file on your computer and then upload the new Markdown file to the GitHub Repository's pages folder; or edit the whole site locally by making a copy.

To edit locally in VSCode:

1. Change directories into your preferred directory for the repo to live.
2. Run `git clone https://github.com/cornell-colab/guides.git`
3. After the command runs, change into the directory for your new cloned repository.
4. Run git remote add main `https://github.com/cornell-colab/guides.git`

You should now have a local version of the repository's main branch on your computer. In every editiong session BEFORE you make a change to the site, use git to pull the remote repository changes. Then push your changes to the remote repository when you're done.