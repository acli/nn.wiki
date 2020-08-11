The state of things, UTF/MIME-wise:

- There’s no MIME support at all.

- There’s no charset support at all.
chset.c claims to provide “Character set support (rudimentary)”,
but that’s inaccurate –
chset.c is really just a stub.
The only function defined there is only called in variable.c;
the only global variable it exports is not used anywhere.

The upstream project:

- The latest release is from *15 years ago*
(5 years older than trn upstream)

- The news.software.nn newsgroup – the official dev/user forum – has zero articles on aioe

This is in even worse shape than trn.