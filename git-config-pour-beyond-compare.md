[gui]

	recentrepo = C:/Qt/Projects


[filter "lfs"]

	clean = git-lfs clean %f

	smudge = git-lfs smudge %f

	required = true


[user]

	name = EDecombe

	email = decombe.etienne@gmail.com


[alias]

	dt = difftool

	mt = mergetool


[diff]
	tool = bc4
[difftool]
	prompt = false
[difftool "bc4"]
	cmd = \"c:/program files (x86)/beyond compare 4/bcomp.exe\" \"$LOCAL\" \"$REMOTE\"
[merge]
	tool = bc4
[mergetool]
	prompt = false
	keepBackup = false
[mergetool "bc4"]
	cmd = \"c:/program files (x86)/beyond compare 4/bcomp.exe\" \"$LOCAL\" \"$REMOTE\" \"$BASE\" \"$MERGED\"
	trustExitCode = true