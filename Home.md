# Welcome to the Smalltalk78 wiki!

## How to publish an update

0. Load updates
1. Inspect your changes: print `Changes contents sort`
2. File out your changes: execute `user filout: 'title-xy.st'` whery `xy` are your initials
3. choose _edit file ..._ from desktop menu and select the `title-xy.st` fileout. Make sure it looks correct. You can delete chunks and save the file.
4. (Optional) Add a message describing your change as `'string'` to the top. End the chunk with a 'do-it' marker (`ctrl-]`). The string will be printed to the transcript when loading updates.
5. To test your update, use the _file in ..._ menu item in a clean image.
6. When the saved file is ready, choose _publish update..._ from desktop menu and select `title-xy.st`. It will be renamed to `0123title-xy.st` and uploaded to https://lively-web.org/users/bert/St78/updates Additionally, it will be added to the `updates.list` index file.
7. That's it! Loading updates should fetch your new update too
8. You may want to reset the changes in your image: `Changes init`
9. All update files should be committed to github, too, but we can do that later.

### If something went wrong when uploading the update

The _publish update..._ menu entry fetches `updates.list`, parses it, then renames your update to `0123title-xy.st`, then uploads it. If the upload fails, you have to rename the update back to `title-xy.st` before trying again. The easiest to do so is using _edit file ..._ to load it, then change the filename by clicking in the title area, then saving the file. This method was introduced in update 305.