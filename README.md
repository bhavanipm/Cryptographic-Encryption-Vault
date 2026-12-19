# Cryptographic-Encryption-Vault
# 
A command-line tool that encrypts and decrypts **entire directories** using **AES-256-GCM**, with a passphrase-protected key hierarchy, encrypted file names, tamper detection, and verified lossless restoration.

Built in Python with the [`cryptography`](https://cryptography.io) library as a hands-on project in applied cryptography and key management.

---

## Features

| Feature | Detail |
|---|---|
| **Recursive directory encryption** | Walks the full tree, preserving structure, empty folders and file permissions |
| **Authenticated encryption** | AES-256-GCM: confidentiality *and* integrity for every chunk |
| **Passphrase-based key derivation** | scrypt (memory-hard) turns the master passphrase into a key-encryption key |
| **Key hierarchy** | Random data key (DEK) wrapped by the passphrase-derived key (KEK) |
| **Cheap passphrase rotation** | Changing the passphrase re-wraps the DEK; no data is re-encrypted |
| **Key file backup** | Verified copy with restrictive permissions and a SHA-256 fingerprint |
| **Per-file subkeys** | HKDF-SHA256 with a random salt per file |
| **Streaming encryption** | 1 MiB chunks, so large files don't exhaust memory |
| **Hidden file names** | Ciphertext stored as random IDs; real paths live in an encrypted manifest |
| **End-to-end integrity** | SHA-256 of each plaintext is verified again after restore |
| **Safe restore** | Blocks path traversal (`../`) from a malicious manifest; skips symlinks on encrypt |

---

## Requirements

- Python 3.8+
- `cryptography`

```bash
pip install cryptography
```

---

## Quick start

```bash
# 1. Encrypt a directory (creates the key file on first run)
python crypto_vault.py encrypt ./my_folder ./my_vault

# 2. Back up the key file (store it somewhere else!)
python crypto_vault.py backup-key ./my_vault/vault.key ./vault.key.backup

# 3. Restore
python crypto_vault.py decrypt ./my_vault ./restored

# 4. Verify nothing changed
diff -r my_folder restored && echo "Identical"
```

### Commands

| Command | Purpose |
|---|---|
| `encrypt <source_dir> <vault_dir> [--keyfile PATH]` | Encrypt a directory into a vault |
| `decrypt <vault_dir> <output_dir> [--keyfile PATH]` | Decrypt and verify a vault |
| `backup-key <keyfile> <backup_path>` | Create a verified backup of the key file |
| `change-passphrase <keyfile>` | Re-wrap the data key under a new passphrase |
| `selftest` | Run the automated end-to-end test suite |

The passphrase is entered via a hidden prompt (minimum 12 characters). For automated testing only, it can be supplied with the `VAULT_PASSPHRASE` environment variable. This is **insecure** because environment variables can be read by other processes.

---

## How it works

### Key hierarchy

```
Master passphrase
      │  scrypt (random 16-byte salt, N=2^15, r=8, p=1)
      ▼
Key-Encryption Key (KEK, 256-bit)
      │  AES-256-GCM wrap
      ▼
Data-Encryption Key (DEK, random 256-bit)  ──►  stored in vault.key (wrapped)
      │  HKDF-SHA256 (random 16-byte salt per file)
      ▼
Per-file key  ──►  AES-256-GCM, 1 MiB chunks
```

### Why this design

- **Wrapped data key.** The passphrase never encrypts data directly. Rotating it only rewrites the small key file.
- **scrypt.** Memory-hard, so offline brute-force with GPUs/ASICs is much more expensive than with plain PBKDF2.
- **Per-file subkeys.** Each file uses a unique key, so nonce reuse across files is not a concern.
- **Chunk binding.** Each chunk's nonce is its counter, and a *final-chunk flag* is included in the authenticated data. This detects chunk **reordering**, **truncation**, and **extension**.
- **File ID as associated data.** A ciphertext file renamed to another file's ID fails authentication, so files can't be silently swapped.
- **Encrypted manifest.** Names, sizes, and hashes aren't exposed on disk.

### Vault layout

```
my_vault/
├── vault.key            # wrapped DEK + KDF parameters (JSON)
├── manifest.enc         # encrypted index: paths, sizes, SHA-256, modes
├── 30b663c1…c3c209.enc  # one encrypted file per source file
└── …
```

### Encrypted file format

```
| "VLT1" (4B) | HKDF salt (16B) | chunk 1 (≤1 MiB + 16B tag) | … | final chunk |
```

---

## Testing

```bash
python crypto_vault.py selftest
```

The self-test builds a tree containing nested directories, an empty directory, a zero-byte file, a Unicode filename, an executable script, and a ~5 MB random file (multi-chunk). It then:

1. Encrypts the directory
2. Creates a key backup
3. Confirms no plaintext appears in the vault files
4. Decrypts **using the backup key** and verifies every SHA-256
5. Compares the original and restored trees
6. Flips one bit in a ciphertext and confirms decryption **fails**
7. Confirms a **wrong passphrase** is rejected

Output is in [`execution_log.txt`](execution_log.txt).

---

## Threat model

**Protects against**
- Someone obtaining the vault directory (stolen disk, leaked backup, cloud storage exposure)
- Offline guessing, made costly by scrypt, provided the passphrase is strong
- Undetected modification, truncation, reordering, or swapping of encrypted files
- Malicious manifests attempting path traversal on restore

---

## Key management best practices

1. **Store the key file separately from the vault.** By default `vault.key` is placed inside the vault directory for convenience. For real use, pass `--keyfile` with a path on different storage.
2. **Keep an offline backup** of the key file (e.g. encrypted USB stored elsewhere) and verify its fingerprint.
3. **Use a long passphrase** (a 5+ word random passphrase is a good choice).
4. **After `change-passphrase`, re-create old backups**, since they still unlock with the old passphrase.
5. **Test your restore** before deleting anything.

---



## Security notice

This is an educational/portfolio project. It uses well-established primitives from a reputable library and has been tested, but it has **not** been independently audited. For protecting critical data, prefer audited tools such as [age](https://github.com/FiloSottile/age), [restic](https://restic.net), or VeraCrypt.

---
## Author
K Bhavani
