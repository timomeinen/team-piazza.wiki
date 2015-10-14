  1. Shutdown TeamCity server
  1. Copy the piazza.zip archive with the plugin into <TeamCity Data Directory>/plugins directory.
  1. Start TeamCity server: the plugin files will be unpacked and processed automatically.

Note: <TeamCity Data Directory> is by default <UserHome>/.BuildServer

A link to the build monitor for Project or Build Type will now be at the bottom of the page for that Project or Build Type.

Enable the status widget for all Build Types you want to appear in the project monitor.
![Enable status widget](images/team_piazza-enable_status_widget.png)

The portraits of team members can be [configured](ConfiguringTeamPortraits) without restarting the server.
