 restore(string $bkdir, string $target): ?bool

Restores the directory $bkdir into $target. Any existing files will be overwritten. However, it will not stop when an error occurs, e.g. permission is denied.