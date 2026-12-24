# What kage is

This is a draft until the first feature is built.

kage encrypts and decrypts files in the [age](https://age-encryption.org/v1) format. A file that it writes can be read by age and rage, and the other way round.

## What it does

Keys of X25519, passphrases, several recipients, armored text, and files of any size in constant memory.

## What it does not do

Signatures, keys in a keyring, and formats other than age.

## What is to be proved

Decrypting with the right key gives back exactly what was encrypted, and a file that was changed or cut off is never reported as whole. That the code takes the same time for every secret is not proved.
