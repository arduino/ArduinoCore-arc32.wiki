# 1. Install `clang-format`

The best way to do this is to ask your package manager which versions of `clang-format`. are available.

## Debian/Ubuntu

From a terminal, enter the following:

    apt-get update
    apt-cache search clang-format

This will present you with a list of available versions. Pick one, and run

    apt-get install clang-format-xxx

replacing `clang-format-xxx` with the full name of the version you picked.

## Fedora
 
From a terminal, enter the following:

    yum search clang-format

This will present you with a list of available versions. Pick one, and run

    yum install clang-format-xxx

replacing `clang-format-xxx` with the full name of the version you picked.

# 2. Add pre-commit hook

Navigate to the root directory of the repository clone to which you wish to apply the hook, open a new file in your favourite text editor (I'm going to use vim)

    cd corelibs-arduino101-fork
    vi .git/hooks/pre-commit

and paste in the following content:

    #!/bin/sh

    format=clang-format-xxx

    if git rev-parse --verify HEAD >/dev/null 2>&1
    then
        against=HEAD
    else
        # Initial commit: diff against an empty tree object
        against=4b825dc642cb6eb9a060e54bf8d69288fbee4904
    fi

    # Redirect output to stderr.
    exec 1>&2

    for file in `git diff-index --cached --name-only HEAD`
    do
        "$format" -i "$file"
    done

**Make sure to replace `clang-format-xxx` on line 3 with your version of clang-format**