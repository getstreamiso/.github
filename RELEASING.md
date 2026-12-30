# Releasing

Nothing is released by a merge. Each version goes through a draft in the repository's **Releases**, which a person
publishes.

1. **Raise the version** in a pull request (the table below), and merge it.
2. **The draft appears** in Releases, with the merged pull requests since the last version, by kind. It is brought up to
   date at each merge until it is published. Write what matters to the user above the marked line: that part stays.
3. **Publish the draft.** That makes the tag, at the commit the draft names. The tag's checks run again and then publish
   the images, or attach the app to the release, a few minutes later. If they fail, nothing is published: fix it and
   release the next number. A tag is never moved.

| Repository | Where the version is | What the tag publishes |
|---|---|---|
| streamiso-web | `VERSION` | Nothing by itself: the server's image takes the pages of its own version |
| streamiso-player | `VERSION` | The player's image, as `x.y.z` and `latest` |
| streamiso | `catalog/internal/config/config.go`, `docs/API.md` | The server's image, as `x.y.z` and `latest` |
| streamiso-tizen | `app/config.xml`, `app/js/util.js` | Nothing: it is signed for each TV |
| streamiso-webos | `app/appinfo.json`, `app/js/util.js` | The `.ipk` |
| streamiso-android | `VERSION` | The signed APK |

**The server, the player and the pages have the same version, published in this order: streamiso-web, streamiso-player,
streamiso.** The server's image is not built without the pages' tag.

## Which number

- `x.y.Z`: corrections, and changes nobody has to act on.
- `x.Y.0`: something new, or something to do when upgrading. Say what, in the notes.

## The kind of a change

Every pull request has one of these labels, and is listed under it in the notes: `breaking`, `security`, `enhancement`,
`performance`, `bug`, `documentation`, `maintenance`, `dependencies`.
