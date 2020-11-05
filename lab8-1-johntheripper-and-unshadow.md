`sudo unshadow passwd shadow >passwords` - Uses the unshadow command between the passwd and shadow files, then sends the result to the passwords file. 

`sudo john --incremental unshadowt1` - Runs john the ripper incrementally, using the unshadowt1 password to be cracked. 

Must use sudo for these commands