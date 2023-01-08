# General Commandline commands

The command line version of the app has been greatly simplified over the C# version, but many things are the same. 

```animeDL {tag} {url} {options}```

The respective tags are nvl for novels and ani for video content. To select a site, you want to use -c {downloader name}

For example, ```animeDL ani {membed link} -c membed -res h```

## All options:
	-d (sets download to true)
	-lim {num}:{num} (selects a range to download from *starts at 0)
	-c {downloader name} (sets a custom downloader name)
	-cauto (for test purposes, so we can drop the tag selector and site selector later)
	-dblk (choose to download an entire series from membed/gogoplay)
	-res {h|l} (if not set, it defaults to ask)
