Welcome to the renotrails wiki!

Notes on batch editing the files.

I used the following to update the HTML tag and add a doctype.
```
grep -rli '<HTML>' * | xargs -i@ sed -i 's/<HTML>/<!DOCTYPE html>\n<HTML LANG="en">/g' @
```
I used the following to run the files through tidy.
```
grep -rli '<HTML' * | xargs -i@ tidy -m @
```