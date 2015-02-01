OlegFs maps OlegDB keys to a filesystem.

For compatibility reasons, all keys without an OlegFs path are positioned in root (/)

Every OlegFs file that is not in root will have a naming that follows this schema:
> dir1/dir2//fname

Where the path is /dir1/dir2/fname (fname being the file name)
The reasons for this schema is to take advantage of prefix matching to obtain list of files in a directory (ie. prefix matching "usr/local//" will give us all files in /usr/local)

Just like most 9p filesystems a "ctl" file will be present for extra features like [ol_spoil(4)](https://olegdb.org/docs/0.1.6/en/documentation.html#ol_spoil)

Some filenames are reserved for OlegFs metadata (such as Access Time, Owner etc.) and will follow this schema:
> dir//.fname.fsmeta