# website
This is a place for my stuff. There are many like it, but this one is mine.

## Writing a new post

```sh
bin/new-post "Post Title"
bin/new-post --date 2027-01-15 "Post Title"
bin/new-post --image ~/Downloads/chart.png "Post Title"
```

This creates `_posts/<year>/YYYY-MM-DD-post-title.md` with the front matter
filled in. The date in the filename is the post's publish date, so rename the
file if you finish it on a later day. Posts dated in the future don't appear on
the site until that date.

`--image` copies the file into `assets/images/<year>/`, sets it as the post's
social preview image, and prints the Markdown for adding it to the post.

Images for a post go in `assets/images/<year>/`. Images used across the site,
like `me.jpg`, stay at the top of `assets/images/`.
