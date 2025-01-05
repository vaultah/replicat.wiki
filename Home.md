# replicat

## Encryption

Replicat supports **encrypted** (the default) and **unencrypted** repositories.

### Encrypted repositories

For encrypted repositories, Replicat will use symmetric encryption to encrypt chunks and snapshots.
In order to use encryption, you will need to choose a *password* and generate the *key* associated
with that password (Replicat will generate the key for you). You'll need both the password and the matching key
to unlock the repository, but how or where you're going to store them is up to you.

You can actually create multiple keys with different passwords and maybe share those with other people.
If you ask Replicat to create a "shared" key, it will copy some of the secrets from your key to the
new key, so that you and the owner of the new key could use deduplication features together, meaning
data uploaded by you could be reused (referenced and decrypted) by the other person.
That other person will also be able to create new "shared" keys by copying secrets that were originally
copied to their key from your key, and so on. Think of it as a web of trust of sorts. If any of this is
not desirable, you can create "independent" keys.

Names of files, file timestamps, and other file metadata within snapshots are encrypted using
a secret that never gets copied to other keys. That is, if you create a snapshot, owners of shared
keys will be able to see it, but there will be no available information about it beyond its storage
name and the table of chunk references (still, they *might* be able to check whether you have
ever uploaded a specific piece of data, as that's what enables shared deduplication).
No data will be accessible if a snapshot was created using an independent key.

The key is a JSON object that contains parameters for the KDF, which will be used to derive
user key from the password, and a private encrypted section, which can only be decrypted
by the owner of the key and the matching password (i.e., it's encrypted and decrypted using
the previously derived user key). The encrypted section contains secrets for the cryptographic
primitives that control how the data is split into chunks, visibility of chunks of data, and more.
</p>


For encrypted repositories, the storage name for the chunk is derived
from the hash digest of its contents <i>and</i> one of the aforementioned secrets, in order to reduce
the chance of successful "confirmation of file" attacks. The chunk itself is encrypted with
the combination of the hash digest of its contents <i>and</i> another one of those secrets, also to combat
"confirmation of file" attack. Note that that these secrets get copied to shared keys in order to
support shared deduplication. Table of chunk references in a snapshot also gets encrypted in a way
that lets owners of shared keys to decrypt it. This helps Replicat to identify which chunks are
still referenced by snapshots and which can be garbage collected.

### Unencrypted repositories

Chunks, snapshots, and all other pieces of data inside unencrypted repositories are stored unencrypted.
The storage names for chunks and snapshots in unencrypted repositories are simply the hash digests of
their contents.