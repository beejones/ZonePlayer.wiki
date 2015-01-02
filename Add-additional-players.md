You can add up to eight players to ZonePlayer.

In order to add a new player you need to change: ZonePlayer / ZonePlayerWpf / MainWindow.xaml 

Step 1: Add additional row(s)
13         <Grid.RowDefinitions> 
14             <RowDefinition Height="100*"/> 
15             <RowDefinition Height="100*"/> 
16             <RowDefinition Height="100*"/> 
17         </Grid.RowDefinitions> 

Step 2: Add additional player grids
21         <Grid Background="Red" Margin="0,1,0,1"> 
22             <Grid.ColumnDefinitions> 
23                 <ColumnDefinition Width="100*"/> 
24                 <ColumnDefinition Width="100*"/> 
25                 <ColumnDefinition Width="100*"/> 
26             </Grid.ColumnDefinitions> 
27             <Grid.RowDefinitions> 
28                 <RowDefinition Height="100*"/> 
29                 <RowDefinition Height="100*"/> 
30                 <RowDefinition Height="100*"/> 
31                 <RowDefinition Height="100*"/> 
32                 <RowDefinition Height="100*"/> 
33             </Grid.RowDefinitions> 
34             <Button Content="Play" Name="playButton0" Grid.Column="1" Grid.Row="0" VerticalAlignment="Center" HorizontalAlignment="Center" Width="75" Click="Start_Click"/> 
35             <Button Content="Stop" Name="stopButton0" Grid.Column="1" Grid.Row="1"  VerticalAlignment="Center" HorizontalAlignment="Center" Width="75" Click="Stop_Click"/> 
36             <Button Content="Next" Name="nextButton0" Grid.Column="1" Grid.Row="2"  VerticalAlignment="Center" HorizontalAlignment="Center" Width="75" Click="Next_Click"/> 
37             <Button Content="Default" Name="defaultButton0" Grid.Column="1" Grid.Row="3"  VerticalAlignment="Center" HorizontalAlignment="Center" Width="75" Click="Next_Click"/> 
38             <Button Content="AudioDevice" Name="zoneAudioDevice0" Grid.Column="0" Grid.Row="3"  VerticalAlignment="Center" HorizontalAlignment="Center" Width="169" Click="Next_AudioDeviceSelect" Margin="4,13,3,7" RenderTransformOrigin="0.5,0.5" Height="27"/> 
39 
 
40             <Label  Content="" Name="zoneName0"  Grid.Column="0" Grid.Row="0" HorizontalAlignment="Left" Margin="0,0,0,0" FontSize="20" Foreground="#FFE6C911" /> 
41             <Label  Content="" Name="zonePlayingName0" Grid.Column="0" Grid.Row="1" Grid.ColumnSpan="1" HorizontalAlignment="Left" Margin="0,0,0,0"  FontSize="20" Foreground="#FFE6C911" /> 
42             <TextBlock  Text="" TextWrapping="Wrap" Name="zonePlayingUri0" Grid.Column="0" Grid.Row="2" Grid.ColumnSpan="1" HorizontalAlignment="Left" Margin="0,0,0,0"  FontSize="11" Foreground="#FFE6C911"  /> 
43             <TextBox  Text="" Name="zoneVolume0" Grid.Column="0" Grid.Row="4" Grid.ColumnSpan="1" HorizontalAlignment="Center"  Margin="0,0,0,0"  FontSize="20" Foreground="#FFE6C911"  TextChanged="zoneVolume_TextChanged" /> 
44             <WindowsFormsHost Grid.Column="2" Grid.ColumnSpan="2" HorizontalAlignment="Left" VerticalAlignment="Top" Width="150" Height="100" > 
45                 <panel:PlayerPanel x:Name="zonePlayer0"/> 
46             </WindowsFormsHost> 
59         </Grid> 

Step 3: Each of Name values need to be unique, so rename the Name property
You need to follow the convention <name><sequence>. so Name="zoneName0" would become Name="zoneName3" if you add one extra player.
