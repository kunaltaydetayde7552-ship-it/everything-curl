# Signature algorithms

The `--sigalgs` option sets specific signature algorithms to use during SSL
session establishment. It was added in curl 8.14.0.

An algorithm can use either a signature algorithm and a hash algorithm pair
separated by a `+`, such as `ECDSA+SHA224`, or its TLS 1.3 signature scheme
name, such as `ed25519`.

Multiple algorithms can be provided by separating them with `:`, such as
`DSA+SHA256:rsa_pss_pss_sha256`. The parameter is available as `-sigalgs` in
the OpenSSL `s_client` and `s_server` utilities.

`--sigalgs` allows an OpenSSL powered curl to make SSL connections with
exactly the signature algorithms requested by the client, avoiding
nontransparent client/server negotiations.

If this option is set, the default signature algorithm list built into
OpenSSL is ignored.

Ask for a signature algorithm like this:

    curl --sigalgs ecdsa_secp256r1_sha256 https://example.com/

See also [Ciphers](ciphers.md).
