First, create the database user:
```
$ createuser -U postgres -D -R -S -E -P vegan
# Password: v3g4n
```

Then, the database itself:
```
$ createdb -U postgres -E utf-8 -O vegan vegandb
```

Finally, run the database migrations:
```
$ mvn flyway:migrate
```