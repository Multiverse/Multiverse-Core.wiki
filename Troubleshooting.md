## <a name="top" href="#wiki-top">•</a> Index
* [World won't load/import or error while loading/importing](#wiki-load-import)

---

### <a name="load-import" href="#wiki-load-import">•</a>World won't load/import or error while loading/importing
**Problem:**
* You attempt to `/mv load` or `/mv import` a world and it fails to load and/or spews errors
* A world fails to load on startup (likely accompanied by errors in console)

**Solutions:**
* If you are using any generators, make sure they are compatible with the version of Craftbukkit you are using.  Incompatible generators are the **number one** cause of world load/import errors.  If you read through the error shown in the console and see the name of a generator _**anywhere**_ within, you most certainly have an issue with your generator plugin.