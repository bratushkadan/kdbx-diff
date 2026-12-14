# kdbx-diff

Compare two local KeePass databases. Requires Python 3 and
[`keepassxc-cli`](https://github.com/keepassxreboot/keepassxc/blob/develop/docs/man/keepassxc-cli.1.adoc)
on your PATH. Run from this directory or invoke the script by its full path.

```sh
./kdbx-diff backup.kdbx current.kdbx
./kdbx-diff backup.kdbx current.kdbx --right-key-file current.keyx
./kdbx-diff backup.kdbx current.kdbx \
  --left-key-file backup.keyx --left-no-password \
  --right-key-file current.keyx --right-no-password
```

The tool prompts separately for each database password. For a database protected
by a password and a key file, supply its key-file option and enter its password
when prompted. The no-password options are for databases that unlock without a
password.

Entries and groups match by their KeePass UUIDs, so a rename or move is reported
as a change. Independently recreated records with different UUIDs appear as an
addition and a removal. The comparison covers current entry strings (including
passwords, usernames, URLs, notes, and custom fields), tags, active expiry dates,
and group names, notes, and placement. It skips entry history, attachments,
icons, record ordering, and other metadata. Records in the recycle bin are
included if present in the export.

Output shows group and entry names, UUIDs, and which fields changed. It omits
field values other than titles and group names. The input databases are read
only. The decrypted XML is passed through a local pipe and held in memory.
No plaintext export file is created.

Exit status: `0` for no differences in compared fields, `1` for differences, and
`2` for an error or cancellation.
