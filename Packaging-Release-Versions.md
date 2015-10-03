The directory where development occurs may not be the same directory where the Wordpress working copy has been checked out.  To resolve this:

     tar -zcvf heypublisher-submission-manager-1.2.0.tar.gz \
       --exclude='.svn' heypublisher-submission-manager

Then unzip the tarball into the Wordpress SVN directory:

    cd ~/heypublisher-submission-manager/trunk
    gunzip < ../../../pif_wp/wordpress/wp-content/plugins/heypublisher-submission-manager-1.2.0.tar.gz | \
       tar --strip-components=1 -xvf -

**DON'T FORGET TO CHANGE THE BASE URL DEFINE TO POINT TO PROD AND TURN OFF DEBUG:**

After committing the changes, deploy the new version by 'tagging' the release:

    svn cp trunk tags/1.2.0
    svn --username=loudlever ci -m "tagging version 1.2.0" tags/1.2.0


Other Repos:

    tar -zcvf smart-navbar-0.0.2.tar.gz --exclude-from=./smart-navbar/.tar_exclude smart-navbar 