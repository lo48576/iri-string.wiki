TODO (or not TODO) list.

Items listed here can be implemented / integrated to `iri-string` crate, but the author doesn't decided whether to implement or not.
If you want the features listed here, feel free to open an issue or [discussions](https://github.com/lo48576/iri-string/discussions).

I myself am not going to make issues for the items here, since I don't need them and the issue created without anyone who needs the feature will be stale for long time. I don't want to create such long-term noise actively.

* Protocol-aware normalization
    + Maybe HTTP/HTTPS can be used in many place?
    + Such normalization won't need to be done on a single string buffer or slice. `url` crate or something like that would be an option.
* [RFC 6874](https://datatracker.ietf.org/doc/html/rfc6874) support
    + RFC 6874 extends `IP-literal` rule defined at RFC 3986.
    + IPv6 addresses with Zone ID (such as `[2001:db8::7%25eth0]`) become accepted as `host`.
        - Note that `%25` is percent-encoded percent (`%`) character.
    + Defining `Rfc6874UriSpec` and `Rfc6874IriSpec` would be useful?
* [RFC 6570](https://datatracker.ietf.org/doc/html/rfc6570) support
    + RFC 6570 adds templating feature for constructing IRI.
    + Maybe this should be done by separate crate?
