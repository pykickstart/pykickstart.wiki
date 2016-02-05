- pykickstart-3.0 (??? 2016)
    - Move from optparse to argparse.  This is already in the works.  The master branch (which is where pykickstart-3.x builds will come from) has already made these changes, while the pykickstart-2 branch (where all pykickstart-2.x builds will come from) raises PendingDeprecationWarnings for everything that will change.  2.x builds will be around for a while and will never include the new optparse code.  You've got some time to adapt.

- pykickstart-4.0 (???)
    - Drop python-2 support