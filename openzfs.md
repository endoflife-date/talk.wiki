The 2.1.99 release needs to be specifically ignored, since it's not a stable release. See following links:

- https://github.com/endoflife-date/endoflife.date/issues/1354
- Reported upstream at https://github.com/openzfs/zfs/issues/13599

We do this by omitting `.99` patch releases via our regex: https://github.com/endoflife-date/endoflife.date/blob/112f30c56b1175f50cefe24143e275af40ada614/products/openzfs.md?plain=1#L12-L14