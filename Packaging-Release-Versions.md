The directory where development occurs may not be the same directory where the Wordpress working copy has been checked out.  To resolve this:

     tar -zcvf heypublisher-submission-manager-1.2.0.tar.gz \
       --exclude='.svn' heypublisher-submission-manager

Then unzip the tarball into the Wordpress SVN directory:

    cd ~/heypublisher-submission-manager/trunk
    gunzip < ../../../pif_wp/wordpress/wp-content/plugins/heypublisher-submission-manager-1.2.0.tar.gz | \
       tar --strip-components=1 -xvf -

**DON'T FORGET TO CHANGE THE BASE URL DEFINE TO POINT TO PROD AND TURN OFF DEBUG:**

After committing the changes, deploy the new version by 'tagging' the release:

1. See the changes to be committed:
```bash
svn status
```
1. To tag the new release:
```bash
TAG=2.1.0
svn cp trunk tags/$TAG
# Remove files you don't intend to commit - like `error.log` - if you want
svn --username=loudlever ci -m "tagging version $TAG" tags/$TAG
```
1. Up the core to stable tag once you've verified it's in WordPress
```bash
svn --username=loudlever ci -m "upping stable version to $TAG" trunk
```


Other Repos:

    tar -zcvf smart-navbar-0.0.2.tar.gz --exclude-from=./smart-navbar/.tar_exclude smart-navbar 