1. use `avidemux` to convert video file to dvd format (menu Auto -> dvd)
2. using avidemux create one frame long "dvd" video to be menu background
3. use `dvdauthor` to create dvd structure.
```xml
<dvdauthor jumppad="1">
  <vmgm>
    <fpc>jump title 1;</fpc>
    <menus>
      <video format="pal"/>
      <audio lang="cs"/>
    </menus>
  </vmgm>
  <titleset>
    <menus>
      <video format="pal" aspect="4:3"/>
      <audio lang="cs"/>
      <pgc>
	<vob file="menu-bg.mpg"/>
      </pgc>
    </menus>
    <titles>
      <video format="pal" aspect="4:3"/>
      <audio format="ac3" channels="2" lang="cs"/>
      <pgc>
	<vob file="video1.mpg" chapters="0,10:00,20:00,30:00,40:00,50:00,1:00:00,1:10:00,1:20:00,1:30:00" />
	<post>exit;</post>
      </pgc>
    </titles>
  </titleset>
</dvdauthor>
```
4. burn image using e.g. k3b

# Notes

### dvdauthor

* http://dvdauthor.sourceforge.net/doc/index.html
* http://dvdauthor.sourceforge.net/doc/dvdauthor.html
* https://sourceforge.net/p/dvdauthor/mailman/message/11543387/
* https://superuser.com/questions/55982/what-is-the-necessary-file-structure-for-a-dvd-to-be-playable

* Some thoughts on DVD authoring http://www.tappin.me.uk/Linux/dvd.html


### DVD Structure
```
VIDEO_TS.IFO         -- VIDEO_TS.* is the first play item
VIDEO_TS.VOB
VIDEO_TS.BUP
VTS_01_0.IFO         -- VTS_01 is the first title set
VTS_01_0.VOB            -- the _0.VOB is the title set's menu
VTS_01_1.VOB            -- the _[1-9].VOB is the title set's video content
VTS_01_2.VOB
VTS_01_0.BUP
VTS_02_0.IFO         -- IFOs contain navigational information
VTS_02_0.VOB         -- VOBs contain Video, Audio & Subtitle streams
VTS_02_1.VOB
VTS_02_0.BUP         -- BUPs are backup IFOs
```

### Create ISO
```
# INPUT_FOLDER is the folder that contains the VIDEO_TS

mkisofs -f -dvd-video -udf -V VOLUMENAME -o OUTPUT.iso /path/to/INPUT_FOLDER
hdiutil makehybrid -iso -joliet -udf -udf-version 1.02 -default-volume-name "VOLUMENAME" -o OUTPUT.iso /path/to/INPUT_FOLDER
```