First, there’s no MIME support at all. No idea where to start.

Then there’s no charset support at all.
chset.c claims to provide “Character set support (rudimentary)”,
but that’s inaccurate —
chset.c is really just a stub.
The only function defined there is only called in variable.c;
the only global variable it exports is not used anywhere.

This is in even worse shape than trn.