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
