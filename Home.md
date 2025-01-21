# replicat

## Encryption

Replicat supports both **encrypted** (the default) and **unencrypted** repositories.

### Encrypted repositories

For encrypted repositories, Replicat will use symmetric encryption to encrypt chunks and snapshots.
To enable encryption, you will need a _key_, which Replicat can generate for you, and an optional
password.

#### Keys

A Replicat key is a JSON object that contains _secrets_ for the cryptographic primitives that
control how the data is split into chunks, visibility of chunks of data, and more. Because
anyone with your key can decrypt your data, you need to store it securely or protect it
with a password. If you provide a password when initialising a repository or adding a new key,
Replicat will encrypt the key using your password. In such cases, _both_ the key and the password
are required to unlock and use the repository.

You can create multiple keys with different passwords and share those with other people.

If you ask Replicat to create a _shared key_, it will copy some of the secrets from your key to
the new key, so that you and the owner of the new key could use deduplication features together,
meaning data uploaded by you could be reused (referenced and decrypted) by the other person.
That other person will also be able to create new shared keys by copying secrets that were
originally copied to their key from your key, and so on. Think of it as a web of trust of sorts.
If this behaviour is undesirable, you can create _independent keys_.

#### Snapshots

Names of files, file timestamps, and all other file metadata within snapshots is encrypted, and it
can only be decrypted by the snapshot creator. Hash digests of chunks referenced by the snapshot
are encrypted and can be decrypted by all owners of shared keys for the purposes of deduplication.
In other words, owners of shared keys may be able to confirm that a specific piece of data exists
within your snapshots.

Snapshot name is simply the hash digest of the encrypted snapshot file.

#### Chunks

When creating a snapshot, the input data is divided into chunks using a content-defined chunking
(CDC) algorithm that incorporates a secret for randomisation. To reduce the risk of successful
confirmation-of-file attacks, chunks are encrypted using a combination of their content's hash digest
and a separate secret. The chunk name is derived from its hash digest and the third secret.

Owners of shared keys can encrypt and decrypt chunks and verify whether a specific chunk of data
exists in the repository. This is possible because the secrets used for content-defined chunking
(CDC), encryption/decryption, and name generation are shared.

### Unencrypted repositories

In unencrypted repositories, chunks, snapshots, and all other data are stored in plaintext.
The storage names for chunks and snapshots are simply the hash digests of their contents.