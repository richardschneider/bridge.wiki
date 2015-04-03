# Making a release

The current version number is maintained in ``package.json`` and ``bower.json``.  The command 

    gulp release --type minor

will increase the minor version number, rebuild the ``dist`` folder, commit the changes and create a tag for the version.  This is all done in the local repository.  So make sure you ``push`` to github

    git push origin master --tags  

## Bower

Bower relies solely on git tags for package version information. This means that in order to "release" a new "version" of your package, you have only to create a new tag in your repository with the new version number for the update.

## NPM

*TODO*



