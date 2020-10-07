For MacOS users experiencing:
`dyld: Library not loaded: /usr/local/opt/gcc@8/lib/gcc/8/libgomp.1.dylib`
please open terminal and enter:

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`

follow any install prompts, then enter:

`brew install gcc@8`

This will install the updated library