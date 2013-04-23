### Error occurring - git push

For older versions of git (lower than 1.7.10):<br>
The following error can occur:<br>
`error: The requested URL returned error: 403 while accessing https://github.com/wikipathways/cytoscape-wikipathways-app.git/info/refs<br>fatal: HTTP request failed`

You can fix this problem by editing the url in the .git/config file in cytoscape-wikipathways-app.<br>
`url = ssh://git@github.com/wikipathways/cytoscape-wikipathways-app.git`
