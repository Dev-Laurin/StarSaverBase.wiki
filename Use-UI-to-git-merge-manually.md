If you don't want to auto-merge and you want to use a UI tool to pick and choose your changes: 

You can set your difftool via your [~/.gitconfig](https://stackoverflow.com/questions/63583479/use-vs-code-as-git-diff-tool) then you can run 
```bash
git checkout master
git difftool local-branch HEAD
```