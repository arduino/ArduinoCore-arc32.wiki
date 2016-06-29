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

Navigate to the root directory of the repository clone to which you wish to apply the hook, and download out pre-commit script:

    cd corelibs-arduino101-fork
    curl https://gist.githubusercontent.com/eriknyquist/d8d3c14406a76bd7d9516a3aaaa3423e/raw > .git/hooks/pre-commit

