# Install environment
## Create Folder
`py -3 -m venv .venv`

## In case of access error
`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process`

## Activate environment
`.venv\scripts\activate`

## Set github url
`git remote set-url origin https://github.com/robb1302/nlp_tool.git`

## Install packages
`& C:/Users/Robert/AppData/Local/Programs/Python/Python37/python.exe -m pip install -U spacy --user`

When in `.venv`

`pip3 install matplotlib`

## Merge Branches

Please do following set of commands in order to merge with the `master`, Assuming that you are in branch `testBranch `and you want to merge the changes with the master,

First checkout to master branch,
`git checkout master`

Now pull the latest changes in master,
`git pull origin master`

Merge with the testBranch
`git merge testBranch`

Push the changes to master
`git push origin master`

That's it, you are done.
