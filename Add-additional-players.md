You can add up to eight players to ZonePlayer.

In order to add a new player you need to change: ZonePlayer / ZonePlayerWpf / MainWindow.xaml 

Step 1: Add additional row(s)
In Grid.RowDefinitions, add one line RowDefinition Height="100*"

Step 2: Add additional player grids
Copy from Grid Background="Red" Margin="0,1,0,1" until the end of Grid tag and paste it after the last Grid.

Step 3: Each of Name values need to be unique, so rename the Name properties in the pasted Grid(s)
You need to follow the convention <name><sequence>. so Name="zoneName0" would become Name="zoneName3" if you add one extra player.
