To install:

    $ cabal install fay fay-base

Or download and unpack:

    $ cabal unpack fay
    $ cd fay
    $ cabal unpack fay-base
    $ cabal install . fay-base/

To run tests from within this directory (you need nodejs installed):

    $ fay-tests

To generate documentation (from within this directory):

    $ fay-docs

Try it out (make sure you have fay-base package installed, or you'll
get an error about missing fay-base):

    $ fay examples/console.hs
    $ node examples/console.js
    Hello, World!

Cabal-dev also works:

    $ cabal-dev install

Given that cabal-dev is installed in a specific dir, you'll wanna
install fay-base in the same dir:

    $ cabal-dev install fay-base

Then run the normal stuff:

    $ cabal-dev/bin/fay-tests
    $ cabal-dev/bin/fay-docs

    $ cabal-dev/bin/fay --no-ghc examples/console.hs
    $ node examples/console.js
    Hello, World!

If you only installed with cabal-dev then you will probably get a 'no
package fay' error from GHC, so you can tell it where to get the
package from with an environment variable:

    HASKELL_PACKAGE_SANDBOX=cabal-dev/packages-7.4.1.conf cabal-dev/bin/fay examples/alert.hs

## fay-base

[fay-base](http://www.github.com/faylang/fay-base) contains Fay's standard library and is needed in order to
use the compiler.