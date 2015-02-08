# Releasing Zenphoto

1. Update `zp-core/version.php` with the new version.
2. Commit the version.php change and push it
   `git commit -a -m 'Zenphoto version [version number]'`
   `git push`
3. From the DevTools repository, copy `tag.sh` and `git_head.sh` to your Zenphoto repository root folder (if you haven't already)
4. Run `tag.sh [version identifier] false` in the command line. This will update the zp-core/githead and add a git tag and push both updates.
5. Post the release blog post.
6. Ensure release is announced to the mailing list, Facebook, Google+, and Twitter.