# So you want to make your own IBIS announcer
If anyone has played games like Omsi then this might be familiar to you.

An IBIS dataset contains data like a table of lines, stations, general order of announcements, station announcements depending on line and route, and service announcements for special cases (ie "Train has broken down, please change to the bus replacement service", "please don't smoke", etc).

This repo already contains a number of IBIS datasets as an example for you to modify.
To start, please navigate to ``lua/uf/IBIS/`` and open any of the files in your favourite text editor.
From there you can start making changes to your heart's desire. You don't even have to really understand much of Lua coding, just stick to the patterns laid out in the files. But first, let's explain some of the sections, shall we?

### UF.AddSpecialAnnouncements()
![VSCodium_QyM2b9un3A](https://github.com/user-attachments/assets/ed4f0ddf-49fd-464d-a1b8-b9eb53d9aa72)
These are the service announcements. The table format sorts these by index number as typed into the IBIS terminal (defined as a string for code reasons - you must keep them as a string rather than a number), followed by the first audio file path, with the value (the number after the equals sign) defining how long the audio file is.

### UF.AddIBISLines()
![image](https://github.com/user-attachments/assets/515470d0-2767-464d-a0ae-0b08f45f6460)
These are the lines available in the dataset. Also formatted as strings rather than numbers, for the above reasons. You notice that they are all set as "equals true", which is done for technical reasons, to make looking them up in the table a bit easier in the code. You don't need to concern yourself with the details, just stick to the same format. Note that lines all need to be numerical as the IBIS device only supports numerical indexes. If you see special characters like "U" or "S" or a tram symbol or what have you, that's because the IBIS device on a train supports special characters. Some variants may also have a certain line prefix hardcoded into them (i.e. Frankfurt uses line 01 to line 09 for their U-Bahn lines and the U is tacked on automatically on trains with an LED display). I've decided to replicate the latter behaviour in order to save on having to code an IBIS device that supports special characters. Prefixes can actually be defined with your datasets as well, which brings us to...

### UF.AddLinePrefixes()
![image](https://github.com/user-attachments/assets/8256a8ab-87bf-4047-aee9-ec7df7cb5dbc)
This one is simple. Just take any line you want and add a prefix to it, or don't. That way, a dataset can contain a mixed set of lines which pertain to both ordinary tram lines and Stadtbahn lines (U for Frankfurt, Rhein/Ruhr, Stuttgart; S for Karlsruhe, etc whatever you like).

### UF.AddIBISDestinations()
![image](https://github.com/user-attachments/assets/0f9cab90-c956-4f34-a03b-760aa23c1c9f)
This adds your table of destinations. Station indexes can be a maximum of three figures, from 000 to 999. This time we're using actual numbers, again for coding convenience. Not much to tell, really. Add your station index numbers and set as values the actual names.

### UF.AddIBISAnnouncementScript()
![image](https://github.com/user-attachments/assets/96f4d8e9-0e5c-48ae-8953-a162705f554a)
This defines which announcements are to be played in which order. Like the comment says, you can add anything to this as you like. In this example, we've got a "next station" announcement followed by the currently set next station (whatever station is displayed on the IBIS screen will be announced). You could add any announcement in any order you like to this, so long as it's defined, like the commend says. It'll be explained in a bit.

### UF.AddIBISAnnouncementMetadata()
![image](https://github.com/user-attachments/assets/765a159e-9628-48f3-8122-a81a244e615e)
This is where you actually define your station announcement order. The table is sorted as outlined in the comment in the screenshot: From outer to inner table, we have: StationIndex, Line, Route, and then from 1 to (in this example) 3 the different parts of the announcement. In this case, The station itself, an interchange announcement, and which side the exit is. The values again denote how long the audio files are, so the announcer doesn't talk over itself.

### UF.AddIBISCommonFiles()
![image](https://github.com/user-attachments/assets/85f24fd7-67f1-4bee-b024-d622bdc15233)
This is where general audio files are stored. They are called upon as defined in the announcement script we've talked about earlier. Same fare as before, you've got the name as the key, and then the file path, followed by the length of the file. Pretty simple, just maintain the overall structure and modify and/or add whatever you like.