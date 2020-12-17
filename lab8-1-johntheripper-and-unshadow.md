`sudo unshadow passwd shadow >passwords` - Uses the unshadow command between the passwd and shadow files, then sends the result to the passwords file. 

`sudo john unshadow1` - non incremental, unshadow1 is the unshadowed file that was created
`sudo john --incremental unshadowt1` - Runs john the ripper incrementally, using the unshadowt1 password to be cracked. 



Must use sudo for these commands