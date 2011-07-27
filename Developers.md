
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

### git repo
If you let **goinstall** clone the repo for you, then you might have to edit `.git/config` or
run `git remote ...` to change the URL. By default, it uses a read-only URL. You might also
consider cloning from your own fork, and issuing pull-requests via GitHub. Unfortunately, you
cannot use **goinstall** to test from your own fork because of the GitHub paths in the `import`
statements, but everything else should work.

## Using gb
* The targets to **gb** are *directories*, not *files*.
* The targets are specified by relative path, from your current dir. `.` is the default, which works when you are in the actual directory you want to build.
* `gb -S` is *very* useful if you have problems.