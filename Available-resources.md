# Home directory

By default, each user has a 10GB quota on the home directory. Ask an administrator if you need more space.

Home is mounted on each machine via NFS. NFS does not perform well under rapid read/write of many small files. A performance degradation caused by a user affects all other users. While rapid read/write is sometimes unavoidable, please be considerate of others.

Full backups of home directories are created every day (see below for details).

# Data directory

Each user gets a 200GB data directory at `/data/_user_`. Ask an administrator if you need more space.

Data directories are also mounted via auto-mount NFS. The directory may not be visible at first if `/data` directory is simply listed. Try accessing a specific directory (e.g. `ls /data/_user_`) to mount the directory.

Data directories are not backed up, and therefore should be used to store (relatively) easily reproducible files.

# Home directory backup

A full backup and daily snapshots of the home directory is available at `/backup/home[.X]/_user_`. Backup is taken every day around midnight. `/backup/home` contains the latest backup, and `/backup/home.X` contains the state of the home directory from X days ago.

Backup directories are also auto-mounted and are thus not mounted unless a specific directory is accessed.

# GPU

See the [[machine list|https://github.com/UTokyo-ICEPP/iut-docs/wiki/Getting-started#available-nodes]] for instructions and hints on using GPU machines.