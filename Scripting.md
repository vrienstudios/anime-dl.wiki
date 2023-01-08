# Layout
- (Required)
- Header as such:
```
# name:(name)
# scraperType:(type)
# version:x.x.x
# siteUri:(url)
```
- SetID function:
```
proc SetID*(id: int) =
  scriptID = id
```

- (Optional)
```
proc GetMetaData*(uri: string): MetaData =
```
```
proc GetNodes*(chapter: Chapter): seq[TiNode] =
```
```
proc GetChapterSequence(uri: string): seq[Chapter] =
```

## Help
For more help, you can refer to the script created by us: https://github.com/vrienstudios/anime-dl/blob/develop/scripts/volarenovels.nims

You can also ask questions in the Discord or DM me for help.