This page is a minimal guide that contains the need to know information about our database.

We are using [Room](https://developer.android.com/training/data-storage/room/) to manage our client side database.

# Local source of truth

We use our database as a local source of truth.  Any editable information should be saved to the database.  The UI should observe the database to get it's state.  This way, when state changes on one screen, it will change everywhere.  

For example, say you have two screens, screen A and screen B.  Both screen A and B display a status.  The user favorites a status on screen B, then returns to screen A.  The status on screen A shows as favorited now because it's observing the database to derive it's state, which was changed on screen B.

# Entities

The primary entities and tables of the database are [located here](https://github.com/MozillaSocial/mozilla-social-android/tree/main/core/database/src/main/java/org/mozilla/social/core/database/model/entities).  

# Collections

Many places in the app use collections of different entities.  For each different type of collection, a table should be created that references the main entity through a [relationship](https://developer.android.com/training/data-storage/room/relationships).  All relationships should also have attached [foreign keys](https://developer.android.com/reference/androidx/room/ForeignKey).

You can view the collections we have in various sub-directories in [the same place the primary entities are located](https://github.com/MozillaSocial/mozilla-social-android/tree/main/core/database/src/main/java/org/mozilla/social/core/database/model/entities).

# Adding Foreign Keys

If you ever add a foreign key to a column that already exists, you **Must** do a destructive migration.  Otherwise, there is a chance that a foreign key exception will be thrown on startup, and crash the app.

# Scheduled deletions

We are using [Work Manager](https://developer.android.com/topic/libraries/architecture/workmanager/) to periodically delete old database entries to keep the database from growing too large.  It is important to consider this when creating a new table.  It may be required to update a query that handles deletion when adding a new table to make sure entries from that table are not deleted through the use of foreign keys.

Before adding a table, you should make sure you understand how the [purge worker](https://github.com/MozillaSocial/mozilla-social-android/blob/main/core/workmanager/src/main/java/org/mozilla/social/core/workmanager/DatabasePurgeWorker.kt) works.
