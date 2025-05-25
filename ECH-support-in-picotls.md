[Encrypted Server Name Indication for TLS 1.3](https://datatracker.ietf.org/doc/draft-ietf-tls-esni/) (ESNI) is an extension to TLS 1.3 that sends the server name in an encrypted form. In later drafts, the ESNI specification evolved into [Encrypted Client Hello](https://datatracker.ietf.org/doc/draft-ietf-tls-esni/17/).

Picotls supports ECH, as defined in https://datatracker.ietf.org/doc/draft-ietf-tls-esni/.

ECH allows a client to contact a "public facing server", which will then pass the
connection to a "private server". The TLS SNI parameter of the Client Hello 
contains the name of the public server. The name of the private server is carried
in the encrypted ECH parameter, which may also contain other sensitive TLS parameters
such as the ALPN or the QUIC transport parameters. The ECH data is encrypted using
a symmetric key, obtained by combining a client chosen key share present in the Client Hello
and another key share published by the public facing server in a configuration
record.

The ECH setup may fail for many reasons, in which case the TLS association is set
between the client and the public facing server. In particular, the connection would
fail if the client used an obsolete configuration, in which case the public facing server
may provide an up-to-date configuration.



## 1. Server Setup

Supporting ECH requires configuring the server and publishing the description of that
configuration (typically in a DNS resource record).
The server is configured with a set of "ECH configuration records", each
of which is tied to an ECH public/private key pair.

### 1.1. Generating ECH Keys

Use openssl 1.1.0 or above to generate a ESNI private key using X25519 or secp256r1.

```
% openssl genpkey -algorithm x25519 > esni-x25519.key
```

```
% openssl ecparam -name secp256r1 -genkey -noout -out esni-secp256r1.key
```

OpenSSL 1.1.0 or above is required for generating X25519 keys.

### 1.2. Generating an ECH configuration

The API `ptls_ech_encode_config()` is used to generate an ECH configuration. Its signature is:
~~~
int ptls_ech_encode_config(ptls_buffer_t *buf, uint8_t config_id, ptls_hpke_kem_t *kem, ptls_iovec_t public_key,
                           ptls_hpke_cipher_suite_t **ciphers, uint8_t max_name_length, const char *public_name);
~~~
The resulting configuration is encoded in the user provided buffer. It can then be published,
for example in the DNS.

### 1.3. Running the Server

When starting an ECH capable server, the application must provide an `ech_opener` callback,
and a list of currently valid ECH configurations.

The ECH extension in TLS is defined as:
~~~
      enum { outer(0), inner(1) } ECHClientHelloType;

      struct {
         ECHClientHelloType type;
         select (ECHClientHello.type) {
             case outer:
                 HpkeSymmetricCipherSuite cipher_suite;
                 uint8 config_id;
                 opaque enc<0..2^16-1>;
                 opaque payload<1..2^16-1>;
             case inner:
                 Empty;
         };
      } ECHClientHello;
~~~
On the server side, picotls decode the "cipher_suite" and "config_id"
parameters, and the "enc" prefix, and then call the "create_opener"
callback, documented in the PTLS context as 'ech.server.create_opener'.

The opener signature is:
~~~
ptls_aead_context_t* ech_opener_callback(ptls_ech_create_opener_t * self,
    ptls_hpke_kem_t** kem, ptls_hpke_cipher_suite_t** cipher, ptls_t* tls, 
    uint8_t config_id, ptls_hpke_cipher_suite_id_t cipher_id, ptls_iovec_t enc, ptls_iovec_t info_prefix)
~~~
with the following parameters:

- 'self' points to the "callback" structure documented in the 
ptls context as ech.server.create_opener. Its first member is the "cb" pointer
to the function, followed by implementation specific parameters.
- 'kem' and "cipher" are output parameters, to be set by the callback.
- 'tls is the ptls context
- 'config_id' and 'cipher_id' are set to the value of the 'config_id' and 'cipher_suite'
  parameters of the ECH extension in the client hello.
- "enc" points to the content of the "enc" field of the ECH extension, i.e.,
  the HPKE encapsulated key.
- "info_prefix" points to the constant used when deriving the ECH keys -- in the
  current code, this is set to "tls ech".

The callback should find a configuration that matches the config_id, then
perform the specified key exchange and return the aead key used to encrypt
the payload.

~~~
/**
 * ECH: creates the AEAD context to be used for "Open"-ing inner CH. Given `config_id`, the callback looks up the ECH config and the
 * corresponding private key, invokes `ptls_hpke_setup_base_r` with provided `cipher`, `enc`, and `info_prefix` (which will be
 * "tls ech" || 00).
 */
PTLS_CALLBACK_TYPE(ptls_aead_context_t *, ech_create_opener, ptls_hpke_kem_t **kem, ptls_hpke_cipher_suite_t **cipher, ptls_t *tls,
                   uint8_t config_id, ptls_hpke_cipher_suite_id_t cipher_id, ptls_iovec_t enc, ptls_iovec_t info_prefix);
~~~

A pointer to this `ech_opener` is provided in the `ech.server.create_opener` parameter of
`struct st_ptls_context_t` that defines the TLS configuration. The application 
can also provide a vector of ECH configurations in the parameter `ech.server.retry_configs`.

(TODO: how do we code that callback?)

### 1.3 Handling a connection

(TODO: document the sequence of callbacks, handshake properties, etc.)

## 1. Client Setup

The client obtains the description
of the configuration (typically through the DNS), passes it to Picotls when
setting up the connection, and can use a post connection API to verify that
the ECH process was successful.

### 2.1. Configuration of TLS context

The client must configure the list of supported key exchanges and KEM in
the in the `ech.client` parameter of `struct st_ptls_context_t`.

### 2.2. Starting an ECH connection

The client retrieves the ECH configuration of the server and
provides them in the `client.ech.configs` parameter of the handshake
properties. After the call, the client can retrieve retries
configurations in the `client.ech.retries` parameter.

(TODO: lots more)

