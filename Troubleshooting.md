Welcome to the complete-trsst wiki!

## Troubleshooting

If encountering: "MalformedURLException: Local host name unknown: java.net.UnknownHostException: nodename nor servname provided, or not known"

This helps:
http://stackoverflow.com/questions/19068977/intellij-cant-start-simple-web-application-unable-to-ping-server-at-localhost
In short, at a terminal, type "hostname" to see your machine's host name, and add it to the line containing localhost in /etc/hosts
Error: Exception thrown by the agent : java.net.MalformedURLException: Local host name unknown: java.net.UnknownHostException: <hostname>