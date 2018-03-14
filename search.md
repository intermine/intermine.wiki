# Current State

InterMine is currently using a very old version of Lucene (3.0.2) for its [keyword search capability](http://intermine.readthedocs.io/en/latest/webapp/keyword-search/#search-results).

For more information on search, please see [this Google doc](https://docs.google.com/document/d/1S_zR0iSrp7WiaUY86btx_CPmsKV8aQZKEu31eSDPw-I).  The relevant parts of that doc should eventually be moved to this wiki page, as this is a much better location for long-lived public technical information and discussion.

# Operation

There are two phases to InterMine search, the index construction phase and the operational phase.  We'll discuss each of these in turn.

## Index construction phase

This occurs during the building of the database for a particular InterMine instance (e.g. Wormmine, Flymine, Humanmine, etc.).  After the main build process, InterMine runs a series of [post-processing tasks](http://intermine.readthedocs.io/en/latest/database/database-building/post-processing/).  One of these is the `create-search-index` tasks which creates the Lucene index.  