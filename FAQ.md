&raquo; [[Home]] &raquo; FAQ

**Q:**

> I tried to put the plugins on a server but core failed to load and they won't run. How do I fix it?

**A:**

The most common cause of this is a misconfigured database. This is covered in [[Getting Started]].
If you do not have a MySQL database to use, you probably want to use SQLite, which stores your database in a file. While this is not recommended for production servers, you can easily test things out and get a feel for how they work:

```yml
database:
  url: jdbc:sqlite:rpkit.db
  dialect: SQLITE
```

This configuration will store the database in rpkit.db in the working directory of your server. You can change the URL to change where the file is stored.
