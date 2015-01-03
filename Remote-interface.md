ZonePlayer has a remote interface by means of WCF.
The address can be changed in settings:  ZonePlayer / ZonePlayerWpf / Properties / Settings.settings. 

Name="RemoteAddress" http://localhost:8087/remote

The interface has the following commands:

command: One of the following values
        Play - play the current item in the playlist
        Stop - stop playing
        Next - play next item in the playlist
        VolUp - increase volume
        VolDown - decrease volume
        VolSet - set the volume
        VolGet - get the current volume setting

zoneName: Name of one of the zones. By default we have zone1, zone2 and zone3

item: optional argument e.g. used in VolSet to indicate the volume.

You can test the remote interface with Visual Studio WCF Test Client.

Default address: http://localhost:8087/remote



