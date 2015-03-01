<HTML>
<HEAD>
	<META HTTP-EQUIV="CONTENT-TYPE" CONTENT="text/html; charset=windows-1252">
	<TITLE></TITLE>
	<META NAME="GENERATOR" CONTENT="OpenOffice 4.0.1  (Win32)">
	<META NAME="AUTHOR" CONTENT="Rainer Vomrath">
	<META NAME="CREATED" CONTENT="20150301;15495716">
	<META NAME="CHANGEDBY" CONTENT="Rainer Vomrath">
	<META NAME="CHANGED" CONTENT="20150301;15502813">
</HEAD>
<BODY LANG="de-DE" DIR="LTR">
<P ALIGN=CENTER STYLE="margin-bottom: 0.2cm; page-break-before: always">
<FONT SIZE=5><B>Installation von ioBroker</B></FONT></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.2cm"><FONT SIZE=4>auf
verschiedenen Systemen</FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><FONT SIZE=4><B>&Uuml;bersicht:</B></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm">Die Installation von
ioBroker ist auf verschiedenen Systemen m&ouml;glich.</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm">Einzige Voraussetzung
ist eine funktionierende Installation von node.js</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm">Daher ist das &uuml;bliche
Vorgehen:</P>
<UL>
	<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm">Installation von
	node.js</P>
	<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm">Erstellen eines
	Installationsordners f&uuml;r ioBroker.</P>
	<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm">Wechsel dorthin
	und Aufruf von <FONT COLOR="#993366"><FONT FACE="Times New Roman, serif"><I><B>npm
	install iobroker</B></I></FONT></FONT></P>
</UL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><FONT SIZE=4><B>Installation
unter Windows:</B></FONT></P>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm"><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">zuerst
muss node.js</SPAN></SPAN></FONT></FONT></FONT><FONT COLOR="#323d4f"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">
installiert werden (download: </SPAN></SPAN></FONT></FONT></FONT><A HREF="http://nodejs.org/">http://nodejs.org/</A><FONT COLOR="#005784"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">)</SPAN></SPAN></FONT></FONT></SPAN></FONT></P>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm">Vereinfacht geht das mit
der Installationsroutine von Bluefox: 
</P>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm">(Download:
<A HREF="http://download.iobroker.org/ioBrokerInstaller.0.5.0.exe"><FONT SIZE=2>http://download.iobroker.org/ioBrokerInstaller.0.5.0.exe</FONT></A>)<BR><BR><BR>
</P>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm">Zielordner erstellen und
darin als Administrator mit der Eingabeaufforderung 
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.2cm"><FONT COLOR="#993366"><I><B>npm
install iobroker</B></I></FONT></P>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm">aufrufen</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><FONT SIZE=4><B>Installation
auf einem ARM-Einplatinencomputer</B></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm">Die wahrscheinlich
verbreitetste M&ouml;glichkeit wird die Installation auf einem
Einplatinencomputer mit ARM &ndash; Prozessor (wie z.B. Raspberry Pi
und seine Nachfolger, jedoch auch diverse NAS-Systeme sein. Deswegen
wird in der Anleitung darauf auch etwas ausf&uuml;hrlicher
eingegangen werden.</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm">Getestet wurde die
Installation auf:</P>
<UL>
	<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0cm">Raspberry Pi</P>
	<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0cm">Raspberry Pi 2</P>
	<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0cm">Cubieboard 3
	(cubietruck)</P>
	<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0cm">Banana Pi</P>
	<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0cm">CuBox i4</P>
</UL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm">zuerst besorgt man sich
eine ausreichend gro&szlig;e und schnelle micro-SD-Karte (Class 10)</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; page-break-before: always">
Dann l&auml;dt man das Debian-Wheezy Image f&uuml;r Cubox von Igor
Pe<FONT FACE="Times New Roman, serif">&#269;</FONT><FONT FACE="Times New Roman, serif">ovnik
herunter: <A HREF="http://www.igorpecovnik.com/2013/12/24/cubietruck-debian-wheezy-sd-card-image/">CuBox_Wheezy
Download</A></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><IMG SRC="//SYN_005/home/Eigene%20Dateien/Dokumente/Privat/Haus/Homematic/Manual_0.2.5_html_579b7092.png" NAME="Grafik1" ALIGN=LEFT WIDTH=567 HEIGHT=716 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm; page-break-before: always">
<FONT FACE="Times New Roman, serif">f&uuml;r den BananaPi l&auml;dt
man nat&uuml;rlich das entsprechende <A HREF="http://www.igorpecovnik.com/2014/09/07/banana-pi-debian-sd-image/">Image</A>
herunter.</FONT></P>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm"><IMG SRC="//SYN_005/home/Eigene%20Dateien/Dokumente/Privat/Haus/Homematic/Manual_0.2.5_html_m41f0d815.png" NAME="Grafik22" ALIGN=LEFT WIDTH=529 HEIGHT=760 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm; page-break-before: always">
<IMG SRC="//SYN_005/home/Eigene%20Dateien/Dokumente/Privat/Haus/Homematic/Manual_0.2.5_html_m5529ec28.jpg" NAME="Grafik29" ALIGN=LEFT WIDTH=529 HEIGHT=655 BORDER=0><BR CLEAR=LEFT><FONT FACE="Times New Roman, serif">Und
f&uuml;r den Cubietruck ebenfalls das entsprechende Image.</FONT></P>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; page-break-before: always">
<IMG SRC="//SYN_005/home/Eigene%20Dateien/Dokumente/Privat/Haus/Homematic/Manual_0.2.5_html_2f5bc002.png" NAME="Grafik32" ALIGN=LEFT WIDTH=529 HEIGHT=604 BORDER=0><BR CLEAR=LEFT><FONT FACE="Times New Roman, serif">F&uuml;r
einen Raspberry Pi oder Raspberry Pi2 findet man das
Betriebssystem-Image Raspbian <A HREF="http://www.raspberrypi.org/downloads/">hier</A></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm"><BR><BR>
</P>
</BODY>
</HTML>