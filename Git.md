# Git

## local aliasing

    git config --global alias.lg = "log --pretty='%C(red)%h%Creset%C(yellow)%d%Creset %s %C(cyan)(%ar)%Creset'"
	
## format output

everything that git outputs is passed through program called pager

    git config --global core.pager delta

    https://github.com/dandavison/delta

## staging

Interactive way of adding chages to staging

    git add --patch

Interactive way of restoring chages

    git restore --patch

Stash everything thats not staged

    git stash push --keep-index

## searching

Find a commit that add/remove line that contains regexp

    git log -S 'regexp'

Search by function name

    git log -L:add:src/calculator.ts
	
## automation

### autosquash

    git config --global rebase.autosquash true

This will squash staged changes to commit {sha}

    git commit --fixup {sha}
    git rebase --interactive --autosquash {sha}~1

    git rebase --interactive --root

### autoStash

    git config --global rebase.autoStash true

## dot notation

compare two branches
commits that are not in main but in my current branch 

    git log main..topic

with aliasies

    git config alias.new 'lg main..HEAD'

    git config alias.missing 'lg HEAD..main'
	
## rebase onto

    git rebase --onto {new-base} {old-base}

## reflog

    git reflog {branch-name}

	git switch @{-1}
	git switch -
	
	git reset --hard {branch-name}@{reflog}
	
	git log --oneline -S 'searchphrase' --walk-reflog --date=local
	
## Reuse Recorded Resolution (ReReRe)

	git config --global rerere.enabled true

	git rerere forget {file-name}
	

## Useful flags

        git commit -am 'message'
        git commit --amend --not-edit

[conference talk](https://www.youtube.com/watch?v=uFrPgUjv_Y8)
[course](https://www.pluralsight.com/courses/git-advanced-tips-tricks)