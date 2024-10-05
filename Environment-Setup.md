

## Generate SSH key

```sh
ssh-keygen -t ed25519 -C "my@personal.email on macbook"
```

## Setup Git

Some options I prefer to set globally, others locally per repository.

```sh
git config --global user.name 'Real Name'
git config --global user.email my@personal.email

# setup rebase for every tracking branch
git config --global pull.rebase true
git config --global rebase.autoStash true
git config --global rebase.autoSquash true

git config --global rebase.instructionFormat "%s (%G?:%aN %ai)"

# To prevent accidental pushes to branches which you’re not ready to push yet
git config --global push.default tracking

# Remember resolved merge conflicts
git config --global rerere.enabled true

# Do not conflict with compiled files specified in .gitattributes
git config --global merge.ours.driver true

# Store passwords permanently in plaintext to ~/.git-credentials file
git config --global credential.helper store
# ... or cache for an hour
git config --global credential.helper 'cache --timeout=3600'

# Fail if any of the committed submodule changes haven’t been pushed
git config --global push.recurseSubmodules check
```

## Manage git settings by repository path

Developers works on many projects, structure code on disk accordingly.  
In my case personal stuff in `~/code/lauriro` (this is my github user)
and work stuff in `~/code/company-1`.

 - `work` is a bad name as it may change

```sh
# Set up a new company
mkdir -p ~/code/company-1
git config --global includeIf.'gitdir:~/code/company-1/**'.path '~/code/company-1/_gitconfig'
git config --file ~/code/company-1/_gitconfig user.email my@company.email

# Specify which public SSH key to use for signing
git config --file ~/code/company-1/_gitconfig user.signingkey ~/.ssh/examplekey.pub
git config --file ~/code/company-1/_gitconfig gpg.format ssh
git config --file ~/code/company-1/_gitconfig gpg.ssh.allowedSignersFile ~/code/company-1/_allowed_signers
echo "my@company.email valid-after="20220101" ssh-ed25519 AAAAC3Nza...EXM my@laptop" >> ~/code/company-1/_allowed_signers

# Sign commits
git config --file ~/code/company-1/_gitconfig commit.gpgsign true

# Sign annotated tags
git config --file ~/code/company-1/_gitconfig tag.gpgsign true

# Use different key
git config --file ~/code/company-1/_gitconfig core.sshCommand "ssh -i ~/.ssh/id_ed25519_company-1 -F /dev/null"

# NOTE: includeIf is executed only in repos matching ~/code/company-1/**, not in ~/code/company-1/ itself
```

## Random git examples

```
# To store a text file directly as a note, use the -F parameter.
git notes --ref junit add -F ./build/test-reports/junit.xml

# Store a binary file in git notes
git notes --ref=pdf-reports add -C $(git hash-object -w report.pdf)
# ... and retrieve the file
git notes --ref=pdf-reports show > report.pdf

```

## Run `npm install` on branch switch or git pull

```sh
git config --global filter.npmInstall.smudge 'cat -;npm install >&2'
echo '/package.json filter=npmInstall' >> .gitattributes
```

