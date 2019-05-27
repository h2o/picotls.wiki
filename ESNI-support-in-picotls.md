[Encrypted Server Name Indication for TLS 1.3](https://datatracker.ietf.org/doc/draft-ietf-tls-esni/) (ESNI) is an extension to TLS 1.3 that sends the server name in an encrypted form.
As of this writing, picotls supports [working group draft-02](https://datatracker.ietf.org/doc/draft-ietf-tls-esni/02/).

## 1. Setup

### 1.1. Generating ESNI Keys

Use openssl 1.1.0 or above to generate a ESNI private key using X25519.

```
% openssl genpkey -algorithm x25519 > esni-x25519.key
```

### 1.2. Generating a ESNI Resource Record

Use the picotls-esni command to build a ESNI Resource Record.  The command takes the private key(s) and the cipher-suites to be supported for encrypting the ESNI extension.

```
% picotls-esni -K esni-x25519.key -c aes128-gcm -c chacha20-poly1305 > esni-rr.bin
```

The output is in binary.

The generated ESNI Resource Record must be deployed to the authoritative DNS server using the TXT record type, with the `_esni` prefix.

## 2. Using the "cli" Command

TBD

## 3. API

TBD