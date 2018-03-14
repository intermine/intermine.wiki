# Current State

InterMine is currently using a very old version of Lucene (3.0.2) for its [keyword search capability](http://intermine.readthedocs.io/en/latest/webapp/keyword-search/#search-results).

For more information on search, please see [this Google doc](https://docs.google.com/document/d/1S_zR0iSrp7WiaUY86btx_CPmsKV8aQZKEu31eSDPw-I).  The relevant parts of that doc should eventually be moved to this wiki page, as this is a much better location for long-lived public technical information and discussion.

The information here is almost certainly incomplete.  If you need more, ping me (justincc) on the InterMine mailing list, in Discord chat or wherever.

# Classes

(these paths may not be completely accurate as they will change between InterMine 1.6 and 2.0)

* **$MINE/dbmodel/resources/keyword_search.properties** - per-mine Lucene keyword configuration properties
* **intermine/api/src/main/java/org/intermine/api/lucene/** - the meat of the code to copy the data in InterMine database objects into the Lucene index during the mine build phase.  Particularly important classes.
  * **InterMineObjectFetcher.java** - plays the key role of extracting InterMine objects our of the database and building the Lucene document before placing that on a queue.
  * **KeywordSearch.java** - pulls documents off the indexing queue and constructs the Lucene index, before stuffing it into the intermine_metadata Postgres table.  Also used during InterMine operation to pull the serialized Lucene index out of the intermine_metadata table and reinflate it into RAM.  Also methods to search the index (this is all terrible design, this should be 2 separate classes with separate concerns - justincc).
* **intermine/web/main/src/org/intermine/web/search/** - contains classes for displaying search results in the InterMine webapp.
* **intermine/webtasks/main/src/org/intermine/web/task/CreateSearchIndexTask.java** - the database build Ant search index task, which invokes the rest of the Lucene index building code.

# Operation

There are two phases to InterMine search, the index construction phase and the operational phase.  We'll discuss each of these in turn.

## Index construction phase

This occurs during the building of the database for a particular InterMine instance (e.g. Wormmine, Flymine, Humanmine, etc.).  After the main build process, InterMine runs a series of [post-processing tasks](http://intermine.readthedocs.io/en/latest/database/database-building/post-processing/).  One of these is the `create-search-index` task which creates the Lucene index.  Chief players here are `InterMineObjectFetcher` which is an independent process that retrieves each InterMineObject and 