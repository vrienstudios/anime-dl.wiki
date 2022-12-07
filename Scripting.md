# Layout
- (Required)
- Header as such:
```
# name:VolareNovels
# scraperType:nvl
# version:0.0.1
# siteUri:https://www.volarenovels.com/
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