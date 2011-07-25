## Collaboration
We refer to skynet via github in imports. This helps people who want to get **skynet** plus dependencies automatically.

    import "github.com/bketelsen/skynet/skylib"
That's a pain to add to each source file, but we do not know a better solution. GoLang devs like that system.

If you want to work within the central repo (`github.com/bketelsen/skynet`), fine. You can use **goinstall** for compilation.

If you would rather work in your own fork, or with branches, inside a `$GOPATH` directory, you cannot easily use **goinstall** for compilation. **gb** might work for you.

    mkdir /foo/src
    export GOPATH=/foo/src:$GOPATH
    goinstall github.com/bketelsen/skynet/skylib
    goinstall github.com/bketelsen/skynet/skygen
    cd /foo/src/github.com/bketelsen/skynet
    git remote add self git://...
    git fetch self
    git branch --set-upstream origin/master master
    # At this point, a second goinstall seems to break, but gb works.
    gb -v -i skygen
    # For now, this is the only directory from which gb works,
    # but at least it works. The -i will cause installation into $GOPATH[0]/bin/skygen
