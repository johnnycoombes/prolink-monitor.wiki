# Library

![Library](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/library.png)

The Library page shows the full playlist tree (folders, smart playlists, any depth) and history. Folders are bold headers, and their playlists are indented under them.

- The tree is read **live from the player's dbserver** first, as soon as the player address is known, including while `export.pdb` is still loading.
- When the live session is down, the tree comes from the USB copy (`exportLibrary.db` through pyrekordbox, or `export.pdb`), read over NFS.
- You can search tracks, open a playlist, and see the tracks currently on decks, with their artwork.
- Track rows put the player's second column where it belongs (artist, album, genre, key, BPM, and so on).
- The page says when OneLibrary is present but not readable yet. A bad date on one OneLibrary row is left blank, and the rest of the table still loads.
- A `pyrekordbox.db6` deprecation warning isn't a library error. `db6` is imported only when `masterdb` is missing.
- A bad `export.pdb` is reported, and the rest of the load continues.

**Diagnostics** saves a read-only JSON report comparing the live tree with the USB copy: folder and playlist counts, tree depth, both trees, and 20 rows side by side. It's also available at `GET /api/library/diagnostics`.

## How the library is read

1. The dbserver session asks the port-discovery service on TCP **12523** for the dbserver port, then connects to the port the player returns.
2. The client number is a number not used by any deck or mixer at the target IP. It's taken from 4 down to 1 when ours would collide.
3. If dbserver fails, Health's library line names the failure: port discovery, client number, or rejected setup. The NFS copy is used meanwhile.
4. For track metadata, `export.pdb` is read first because that row holds the ANLZ path. `exportLibrary.db` is used when it has the same id. A readable OneLibrary file with no content rows doesn't hide the `export.pdb` row.

Nothing is written back to the player or the USB.

The Windows zip includes `pyrekordbox`, `sqlcipher3` and `sqlite3`. A source checkout installs OneLibrary from `requirements-onelibrary.txt`.

See [Pro DJ Link Protocol](Pro-DJ-Link-Protocol) for the dbserver requests and files, and [HTTP and SSE API](HTTP-and-SSE-API) for the library endpoints.
