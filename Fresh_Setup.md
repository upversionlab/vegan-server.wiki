First, create the database user:
```
$ createuser -U postgres -D -R -S -E -P vegan
# Password for the new Role: v3g4n
# Enter it again: v3g4n
# Password: <your_own_password>
```

Then, the database itself:
```
$ createdb -U postgres -E utf-8 -O vegan vegandb
```

Finally, run the database migrations:
```
$ mvn flyway:migrate
```