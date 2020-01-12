This is a replacement for the README.md since it will change constrantly during development

***

# Trying to make CKEditor5 work with Vanilla...

### What's working:

- Basic editing
- Image Upload
- Mentioning
- Tag completion

### What's untested
- HTML: supported formatting differences between Classic built and Vanillas allowed tags
- Image upload for animated gif seems to be broken (because of media endpoint?)

### What needs rework
- Upload is done with the /api/v2/media endpoint which uses "embed" as ForeignTable in GDN_Media. Should be either discussion or comment and ForeignID should be discussions/comments ID. Furthermore a thumb should always be generated. Drafts have IDs so ForeignTable for uploads should be "Draft"; AfterSaveDiscussion/Comment should try to exchange Draft + ID in Media table by Discussion/Comment and ID

### What must be implemented
- ~mention feature~
- emojies

### What could be optimized
- Use /api/v2/users/by-names/ for mentions and show user avatars next to their names like it is shown [here](https://ckeditor.com/docs/ckeditor5/latest/examples/framework/chat-with-mentions.html)