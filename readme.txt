
saipr@DAVULURIS MINGW64 ~/Downloads/Repositories/JRTP_HDFCBankApp (main)
$ git add a
fatal: pathspec 'a' did not match any files

saipr@DAVULURIS MINGW64 ~/Downloads/Repositories/JRTP_HDFCBankApp (main)
$ git add readme
fatal: pathspec 'readme' did not match any files

saipr@DAVULURIS MINGW64 ~/Downloads/Repositories/JRTP_HDFCBankApp (main)
$ git add
Nothing specified, nothing added.
hint: Maybe you wanted to say 'git add .'?
hint: Disable this message with "git config set advice.addEmptyPathspec false"

saipr@DAVULURIS MINGW64 ~/Downloads/Repositories/JRTP_HDFCBankApp (main)
$ git add .

saipr@DAVULURIS MINGW64 ~/Downloads/Repositories/JRTP_HDFCBankApp (main)
$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   a.java.txt
        new file:   b.java.txt
        new file:   readme.txt
