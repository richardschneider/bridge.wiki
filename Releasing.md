# Making a release

The current version number is maintained in ``package.json`` and ``bower.json``.  The command 

    gulp bump --type minor

will increase the minor version number, commit the changes and create a tag for the version.  This is all done in the local repository.  So make sure you ``push`` to github.

Next you need to update the package managers (``npm`` and ``bower``) with the new release.



