# PQC

The `pqc/*` modules are the start of post-quantum cryptography primitives written in Koji. They
are implemented in Koji, with no external cryptographic library.

Current status: foundation and ML-KEM. This is not a complete PQC suite and it has no independent
security certification.

## Modules

- `pqc/bytes`: byte comparison and clearing helpers.
- `pqc/encoding`: hexadecimal encoding and decoding.
- `pqc/entropy`: random bytes from the system random source.
- `pqc/sha3`: SHA-3-256 and SHA-3-512 (FIPS 202).
- `pqc/shake`: SHAKE128 and SHAKE256 (FIPS 202).
- `pqc/xof`: a Keccak absorb/squeeze state used by SHAKE-based sampling.
- `pqc/mlkem`: ML-KEM-512, ML-KEM-768 and ML-KEM-1024 (FIPS 203).

## SHA-3 and SHAKE

```kj
import { sha3_256, sha3_512 } from 'pqc/sha3'
import { shake128, shake256 } from 'pqc/shake'
import { encodeHex } from 'pqc/encoding'

immut digest = sha3_256([byte(0x61), byte(0x62), byte(0x63)])
print(encodeHex(digest))

immut out = shake256([], 32)
print(out.length())
```

`sha3_256(bytes)` and `sha3_512(bytes)` return digest bytes. `shake128(bytes, length)` and
`shake256(bytes, length)` return `length` bytes.

## Random bytes

```kj
import { randomBytes } from 'pqc/entropy'

match (randomBytes(32)) {
    Ok(bytes) => print(bytes.length())
    Err(error) => print(error)
}
```

`randomBytes` reads from the operating system random source. The initial supported systems are
Linux and Windows through the existing host interface, and macOS through the same host interface.
It returns `Err` when the system source is unavailable.

## Byte helpers

`pqc/bytes.equal` compares two byte lists and reads every byte when lengths match. `pqc/bytes.wipe`
sets every byte of a mutable byte list to zero. Wiping clears that list value, but it cannot erase
other copies that may exist.

## ML-KEM

```kj
import { mlkem768, generateKeyPair, encapsulate, decapsulate } from 'pqc/mlkem'

match (generateKeyPair(mlkem768())) {
    Ok(pair) => {
        match (encapsulate(mlkem768(), pair.ek, messageSeed)) {
            Ok(enc) => {
                // enc.sharedSecret is the 32-byte shared key
                // decapsulate(mlkem768(), pair.dk, enc.ciphertext) returns the same key
            }
            Err(e) => print(e.message)
        }
    }
    Err(e) => print(e.message)
}
```

`keyGen(params, d, z)` is the deterministic FIPS 203 constructor (32-byte `d` and `z`).
`generateKeyPair(params)` reads seeds from the system random source. `encapsulate` takes a 32-byte
message seed and returns a ciphertext and a 32-byte shared key. `decapsulate` performs implicit
rejection as specified by FIPS 203.

## Limits

- SHA-3-256, SHA-3-512, SHAKE128, SHAKE256, hex encoding, byte helpers, system entropy and ML-KEM
  (512/768/1024) are implemented.
- `pqc/dsa` and `pqc/slhdsa` provide simplified hash-based signature APIs (`keyGen`, `sign`,
  `verify`) implemented in Koji for development and testing. They are not FIPS 204/205
  implementations and are not certified.
- ML-KEM is validated against selected official ACVP vectors. There is no claim of production
  readiness or FIPS certification.
