<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<HTML>
<HEAD>
	<META HTTP-EQUIV="CONTENT-TYPE" CONTENT="text/html; charset=windows-1252">
	<TITLE></TITLE>
	<META NAME="GENERATOR" CONTENT="OpenOffice 4.0.1  (Win32)">
	<META NAME="AUTHOR" CONTENT="Rainer Vomrath">
	<META NAME="CREATED" CONTENT="20150301;15495716">
	<META NAME="CHANGEDBY" CONTENT="Rainer Vomrath">
	<META NAME="CHANGED" CONTENT="20150301;15502813">
	<STYLE TYPE="text/css">
	<!--
		H4.cjk { font-family: "SimSun" }
		H4.ctl { font-family: "Mangal" }
		CODE.cjk { font-family: "NSimSun", monospace }
	-->
	</STYLE>
</HEAD>
<BODY LANG="de-DE" DIR="LTR">
<P ALIGN=CENTER STYLE="margin-bottom: 0.2cm"><FONT SIZE=6><B>ioBroker</B></FONT></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.2cm"><FONT SIZE=5><B>Handbuch</B></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; font-style: normal; font-weight: normal; line-height: 100%">
<BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; font-style: normal; line-height: 100%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Allgemeines</B></FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; font-style: normal; font-weight: normal; line-height: 100%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>ioBroker
ist eine Integrationsplattform f&uuml;r das <I>Internet der&nbsp;Dinge</I>&nbsp;und
dient als zentraler Server f&uuml;r Smart Home / Building Automation
/ Assisted Living. ioBroker kann &uuml;ber modulare &quot;Adapter&quot;
mit diversen Systemen und Ger&auml;ten kommunizieren, dank der
Tochterprojekte &quot;DashUI&quot; und &quot;ScriptGUI&quot; kann
ioBroker Visualisierungen mit v&ouml;lliger Gestaltungsfreiheit
bieten und erm&ouml;glicht die Erstellung von Automatismen/Abl&auml;ufen
ohne Programmierkenntnisse.</FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; line-height: 100%"><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">ioBroker
hat das Ziel ein m&ouml;glicher Ersatz f&uuml;r Software wie z.B.
</SPAN></SPAN></FONT></FONT></FONT><A HREF="http://www.openhab.org/" TARGET="_blank">OpenHAB</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">
</SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">oder
</SPAN></SPAN></FONT></FONT></FONT><A HREF="http://thethingsystem.com/" TARGET="_blank">The
Thing System</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">
</SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">zu
sein.</SPAN></SPAN></FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; line-height: 100%"><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">ioBroker
ist der Nachfolger von &bdquo;</SPAN></SPAN></FONT></FONT></FONT><A HREF="http://ccu.io/">CCU.IO</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">&ldquo;</SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">,
ein in der deutschen Homematic-Community recht erfolgreiches Projekt.
ioBroker wird seinen Vorteil auch aus Fehlern in den CCU.IO Konzepten
ziehen, viele Dinge werden wesentlich besser von Grund auf neu
angegangen, aber viele Konzepte und viel Code von CCU.IO wird auch
wiederverwendet werden k&ouml;nnen, alle verf&uuml;gbaren
CCU.IO-Addons (&quot;yahui&quot;, &quot;DashUI&quot;, &quot;ScriptGUI&quot;,
...) und alle CCU.IO-Adapter k&ouml;nnen mit vertretbarem Aufwand auf
ioBroker portiert werden.</SPAN></SPAN></FONT></FONT></FONT></P>
<H4 CLASS="western" ALIGN=JUSTIFY STYLE="margin-top: 0cm; margin-bottom: 0.2cm; font-style: normal; line-height: 100%">
<BR><BR>
</H4>
<H4 CLASS="western" ALIGN=JUSTIFY STYLE="margin-top: 0cm; margin-bottom: 0.2cm; font-style: normal; line-height: 100%">
<FONT COLOR="#333333"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Betriebssystem
und Hardware</B></FONT></FONT></FONT></H4>
<P STYLE="margin-bottom: 0.2cm; line-height: 100%"><A HREF="https://github.com/iobroker/ioBroker.nodejs/">ioBroker.nodejs</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal"><SPAN STYLE="background: transparent">
sollte auf jeder Hardware und Betriebssystem laufen, auf dem </SPAN></SPAN></SPAN></FONT></FONT></SPAN></FONT><A HREF="http://nodejs.org/">Node.js</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal"><SPAN STYLE="background: transparent">
l&auml;uft </SPAN></SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">(ARM,
x86, Windows, Linux, OSX). </SPAN></SPAN></FONT></FONT></FONT>
</P>
<P STYLE="margin-bottom: 0.2cm; font-style: normal; font-weight: normal; line-height: 100%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Da
ioBroker f&uuml;r jede Adapterinstanz einen neuen Node.js-Prozess
startet, wird das zur Verf&uuml;gung stehende RAM zum limitierenden
Faktor. Der ben&ouml;tigte Footprint eines einzelnen Adapters liegt
bei etwa 10-60MB.</FONT></FONT></FONT></P>
<P STYLE="margin-bottom: 0.2cm; line-height: 100%"><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Ein
x86 oder ARM basierendes System wie </SPAN></SPAN></FONT></FONT></FONT><A HREF="http://www.bananapi.org/p/product.html">BananaPi</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal"><SPAN STYLE="background: transparent">
</SPAN></SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">oder
</SPAN></SPAN></FONT></FONT></FONT><A HREF="http://www.exp-tech.de/Mainboards/ARM/Cubietruck.html">Cubietruck</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal"><SPAN STYLE="background: transparent">
mit einem </SPAN></SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Debian
Linux als Betriebssystem wird empfohlen.</SPAN></SPAN></FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; font-style: normal; font-weight: normal; line-height: 100%">
<BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; font-style: normal; line-height: 100%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Adapter</B></FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; line-height: 100%"><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">&Uuml;ber
sogenannte &quot;Adapter&quot; kommuniziert ioBroker mit
unterschiedlichsten Systemen, aus dem Bereich Smart Home z.B. mit
HomeMatic, KNX, FS20 und EnOcean, aus dem Bereich Home Entertainment
mit Sonos-Systemen, Dreamboxen, diversen AV-Receivern und SmartTVs,
mit unterschiedlichsten Webservices und diverser Software wie z.B.
MySQL oder Graphite.</SPAN></SPAN><B> </B></FONT></FONT></FONT>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; line-height: 100%"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; line-height: 100%"><BR><BR>
</P>
<TABLE WIDTH=928 BORDER=0 CELLPADDING=2 CELLSPACING=0>
	<COL WIDTH=152>
	<COL WIDTH=643>
	<COL WIDTH=121>
	<THEAD>
		<TR BGCOLOR="#ffffff">
			<TH WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><B>Adapter</B></P>
			</TH>
			<TH WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><B>Beschreibung</B></P>
			</TH>
			<TH WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<B>Status</B></P>
			</TH>
		</TR>
	</THEAD>
	<TBODY>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>system
				services</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/adapter/admin/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">admin</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Das
				user interface zur Verwaltung von ioBroker. Bequemes installieren
				und update von Adaptern, verwalten, konfigurieren von
				Adapterinstanzen und mehr</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/adapter//history/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">history</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Loggen
				der Zust&auml;nde von Datenpunkten. Automatische L&ouml;schung
				von &auml;lteren Daten nach Zeit, sowie Speicherung bei jeder
				Aktualisierung oder nur bei &Auml;nderung kann f&uuml;r jeden
				Datenpunkt einzeln konfiguriert werden.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/adapter//legacy/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">legacy</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://ccu.io/">CCU.IO</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">-</SPAN></SPAN></FONT>kompatibler
				Webserver. Kommt mit &bdquo;<A HREF="http://ccu.io/manual.html#simpleapi">SimpleAPI</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">&ldquo;</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				beta, <FONT COLOR="#ff6600"><FONT SIZE=2>nicht weiter&shy;entwic&shy;kelt</FONT></FONT></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.socketio"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">socketio</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://socket.io/">Socket.io</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>Server</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				beta</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/web/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">web</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://expressjs.com/">Express</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>basierter webserver</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				beta</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/web/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">websocket</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://expressjs.com/">Express</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">un</SPAN></SPAN></FONT><FONT COLOR="#000000">d</FONT>
				<A HREF="http://socket.io/">Socket.io</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>basierter webserver</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				alpha</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>automation</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/smiling-Jack/ioBroker.logic/blob/master/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">logic</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Grafische
				Javascript Entwicklungsumgebung (<A HREF="https://github.com/smiling-Jack/CCU-IO.ScriptGUI">ScriptGUI</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">)</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/javascript/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">javascript</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Javascript
				und CoffeeScript script engine. 
				</P>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Javascripts/Node.js
				asynchrone Programmierung nutzen mit komfortablen Methoden um
				events und schedule events zu subscriben mit eleganten
				scheduling-features.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><SPAN STYLE="font-weight: normal">beta</SPAN></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">virtual</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Map
				states into virtual namespaces and apply basic rules on the
				mappings (average, sum, min, max, offset, factor, toggle,
				timeout, history pattern matching and more).</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">scenes</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Create
				and sequence scenes</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">trigger</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Trigger
				simple actions, scenes or scripts by state change pattern
				recognition (&quot;reverse-scenes&quot;)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">python</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Python
				script engine</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">php</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">PHP
				script engine</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152 HEIGHT=13></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>user
				interfaces</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.mobile">mobile</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>
				</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://jquerymobile.com/">jQuery
				Mobile</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>basiertes User Interface (Nachfolger von
				<A HREF="https://github.com/hobbyquaker/yahui">yahui</A>)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				alpha</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.vis"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">vis</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Template
				basiertes HTML5 User Interface (Nachfolger von <A HREF="https://github.com/hobbyquaker/DashUI">DashUI</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				&ndash;</SPAN></SPAN></FONT> das erfolgreicheUI-Builder-Framework
				von <A HREF="http://ccu.io/">CCU.IO</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">.</SPAN></SPAN></FONT>
				Hier gibt es <A HREF="http://dashui.ccu.io/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">DashUI
				Demos</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.slim"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">slim</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Einfache
				javascript library um custom User Interfaces mit HTML  zu
				erstellen (ehemals <A HREF="https://github.com/hobbyquaker/SlimUI">SlimUI</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152 HEIGHT=14></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>home
				automation</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/hobbyquaker/ioBroker.cul"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">cul</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Verschiedene
				Funk-Ger&auml;te( <A HREF="http://www.elv.de/fs20-funkschaltsystem.html">FS20</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">,</SPAN></SPAN></FONT>
				<A HREF="http://www.eq-3.de/max-heizungssteuerung.html">MAX!</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">,</SPAN></SPAN></FONT>
				FHT, HMS, ...) mittels <A HREF="http://busware.de/tiki-index.php?page=CUL">CUL</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">/</SPAN></SPAN></FONT><A HREF="http://busware.de/tiki-index.php?page=COC">COC</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">und</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><A HREF="http://culfw.de/">culfw</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">ansteuern.</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				alpha</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.artnet"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">artnet</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://en.wikipedia.org/wiki/DMX512">DMX512</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">-
				Ger&auml;te</SPAN></SPAN></FONT> &uuml;ber <A HREF="http://en.wikipedia.org/wiki/Art-Net">Art-Net</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>(B&uuml;hnenbeleuchtung: LED RGB Lampen und
				Effekte, Dimmer und Schalter, Lauflicht, Nebelmaschinen und
				vieles mehr ansteuern.)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				alpha</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">digital</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.digitalstrom.com/">DigitalSTROM</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Ger&auml;te</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">ansteuern</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">EnOcean</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">EnOcean
				Ger&auml;te &uuml;ber <A HREF="http://www.element14.com/community/docs/DOC-55169/l/enocean-pi-transforms-raspberry-pi-into-a-wireless-gateway?CMP=PRR-GLO-13-0042">EnOcean
				Pi</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">ansteuern</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.hm-rpc"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">hm-rpc</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.homematic.com/">Homematic</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>XML-RPC. Homematic Ger&auml;te &uuml;ber die
				 Bidcos-Schnittstellen (unbegrenzte Anzahl von CCUs,
				<A HREF="https://github.com/ioBroker/ioBroker/blob/master">RF-LAN-Adapter</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">mit</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT> rfd und <A HREF="http://homegear.eu/">Homegear</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">)
				</SPAN></SPAN></FONT>steuern.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.hm-rega"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">hm-rega</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Auslesen
				der Homematic CCU1 oder <A HREF="http://www.eq-3.de/produkt-detail-zentralen-und-gateways/items/homematic-zentrale-ccu-2.html">CCU2</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>Logikschicht &quot;ReGaHSS&quot; (ben&ouml;tigt
				hm-rpc)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.hue"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">hue</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Steuern
				von</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><A HREF="http://www.meethue.com/">Philips
				Hue</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>LED Lampen und Stripes, Smartlink f&auml;hig
				zu LivingColors und LivingWhites</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">homeeasy</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.elro.eu/en/produkte/cat/home-automation/home-easy-next"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Home
				easy</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/GermanBluefox/ioBroker.homepilot"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">homepilot</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://homepilot.rademacher.de/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Rademacher
				Homepilot</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.knx"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">knx</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.knx.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">KNX</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">maxcube</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Steuerung
				von</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><A HREF="http://www.eq-3.de/max-heizungssteuerung.html">MAX!</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">&uuml;ber
				den</SPAN></SPAN></FONT> MAX! Cube</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">modbus</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.modbus.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Modbus</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/GermanBluefox/ioBroker.z-wave"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">z-wave</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.z-wave.com/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Z-Wave</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>home
				entertainment</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">dream</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.dream-multimedia-tv.de/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Dreambox</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.irtrans"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">irtrans</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.irtrans.de/de/index.php">IRTrans</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>Senden und empfangen von infrarot Befehlen</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.lirc"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">lirc</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.lirc.org/">LIRC</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Senden
				und empfangen von infrarot Befehlen</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.mpd"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">mpd</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.musicpd.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">mpd</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.onkyo"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">onkyo</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Onkyo
				AV Receiver</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">plex</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://plex.tv/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Plex</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.sonos"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">sonos</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.sonos.com/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Sonos</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">xbmc</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://xbmc.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">XBMC</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">...</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">...several
				TVs and AV Receivers (Pioneer, Onkyo, Yamaha, Samsung, ...)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>messaging</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.email"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">email</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Versenden
				von eMails</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.imap"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">imap</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">ioBroker
				&uuml;ber emails in Klartext steuern mittels imap Protokoll</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">growl</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://growl.info/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Growl</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">nma</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.notifymyandroid.com/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Notify
				My Android</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.pushover"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">pushover</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://pushover.net/">Pushover</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Nachrichten
				verschicken</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.pushbullet"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">pushbullet</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://www.pushbullet.com/">Pushbullet</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Nachrichten
				verschicken</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>generic
				protocols</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.mqtt"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">mqtt</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://mqtt.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">MQTT</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.ping"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">ping</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">&quot;ping&quot;
				nutzen um konfigurierte IP-Adressen abzufragen.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.rest"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">rest</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://de.wikipedia.org/wiki/Representational_State_Transfer">REST</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">kompatible</SPAN></SPAN></FONT>
				API</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.snmp"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">snmp</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">SNMP</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.telnet"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">telnet</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Telnet
				Client. Mit einem Server verbinden und Daten senden und
				empfangen.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/GermanBluefox/ioBroker.xmpp"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">xmpp</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://en.wikipedia.org/wiki/XMPP"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">XMPP</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">xpl</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://xplproject.org.uk/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">xPL</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>smart
				metering</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/hobbyquaker/iobroker.b-control-em"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">b-control-em</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.b-control.com/fileadmin/Webdata/b-control/Uploads/Energiemanagement_PDF/EM300_Datenblatt_rev_100.pdf"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">B-Control
				Energy Manager</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">plugwise</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.plugwise.com/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Plugwise</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>external
				software</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/history/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">graphite</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Gro&szlig;e
				Mengen History-Daten Manage verwalten und grafisch aufarbeiten
				mit <A HREF="http://graphite.wikidot.com/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Graphite</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.nagios"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">nagios</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Offer
				selected objects as&nbsp;<A HREF="http://www.nagios.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Nagios</SPAN></SPAN></FONT></A>/<A HREF="https://www.icinga.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Icinga</SPAN></SPAN></FONT></A>&nbsp;checks
				with optional performance data, include nagios hosts as ioBroker
				objects</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>weather</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.dwd"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">dwd</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Wetterwarnungen
				des <A HREF="http://www.dwd.de/">DWD</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">abrufen
				und anzeigen </SPAN></SPAN></FONT><FONT COLOR="#000000">(nur</FONT>
				Deutschland)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.yr"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">yr</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">48h
				Wettervorhersagen von <A HREF="http://yr.no/">yr.no</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">abrufen</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>(weltweit)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>hardware</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">arduino</P>
			</TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.gpio"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">gpio</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">GPIOs,
				SPI, I2C und 1-Wire auf Raspberry Pi, Banana Pi, Cubietruck, &hellip;
				benutzen</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">owfs</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">1-Wire
				Ger&auml;te &uuml;ber (<A HREF="http://owfs.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">http://owfs.org/</SPAN></SPAN></FONT></A>)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">piface</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.piface.org.uk/">PiFace</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">benutzen</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">tessel</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://tessel.io/">Tessel</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><A HREF="https://tessel.io/modules">Module</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">benutzen</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>sonstiges</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.fritz"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">fritz</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://avm.de/produkte/fritzbox/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">FRITZ!Box</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.geofency"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">geofency</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.geofency.com/">Geofency</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>webhooks empfangen</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.ical"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">ical</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">iCal/VCALENDAR
				Daten abrufen und anzeigen</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				alpha</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">noble</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Bluetooth
				Niedrigenergieger&auml;te mit <A HREF="https://github.com/sandeepmistry/noble">noble</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>(<A HREF="http://www.parrot.com/flowerpower">Parrot
				Flower Power</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>, ...)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.text-commands"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">text-commands</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">ioBroker
				mit Klartextbefehlen steuern, wie &quot;Mach das aLicht im
				Wohnzimmer an&quot;. Wird von anderen Adaptern benutzt.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.sayit"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Sayit</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Text
				to speech Adapter</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				Sayit</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm; line-height: 100%"><BR><BR>
</P>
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
<P ALIGN=JUSTIFY STYLE="<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<HTML>
<HEAD>
	<META HTTP-EQUIV="CONTENT-TYPE" CONTENT="text/html; charset=windows-1252">
	<TITLE></TITLE>
	<META NAME="GENERATOR" CONTENT="OpenOffice 4.0.1  (Win32)">
	<META NAME="AUTHOR" CONTENT="Rainer Vomrath">
	<META NAME="CREATED" CONTENT="20150301;15495716">
	<META NAME="CHANGEDBY" CONTENT="Rainer Vomrath">
	<META NAME="CHANGED" CONTENT="20150301;15502813">
	<STYLE TYPE="text/css">
	<!--
		H4.cjk { font-family: "SimSun" }
		H4.ctl { font-family: "Mangal" }
		CODE.cjk { font-family: "NSimSun", monospace }
	-->
	</STYLE>
</HEAD>
<BODY LANG="de-DE" DIR="LTR">
<P ALIGN=CENTER STYLE="margin-bottom: 0.2cm"><FONT SIZE=6><B>ioBroker</B></FONT></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.2cm"><FONT SIZE=5><B>Handbuch</B></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; font-style: normal; font-weight: normal; line-height: 100%">
<BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; font-style: normal; line-height: 100%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Allgemeines</B></FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; font-style: normal; font-weight: normal; line-height: 100%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>ioBroker
ist eine Integrationsplattform f&uuml;r das <I>Internet der&nbsp;Dinge</I>&nbsp;und
dient als zentraler Server f&uuml;r Smart Home / Building Automation
/ Assisted Living. ioBroker kann &uuml;ber modulare &quot;Adapter&quot;
mit diversen Systemen und Ger&auml;ten kommunizieren, dank der
Tochterprojekte &quot;DashUI&quot; und &quot;ScriptGUI&quot; kann
ioBroker Visualisierungen mit v&ouml;lliger Gestaltungsfreiheit
bieten und erm&ouml;glicht die Erstellung von Automatismen/Abl&auml;ufen
ohne Programmierkenntnisse.</FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; line-height: 100%"><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">ioBroker
hat das Ziel ein m&ouml;glicher Ersatz f&uuml;r Software wie z.B.
</SPAN></SPAN></FONT></FONT></FONT><A HREF="http://www.openhab.org/" TARGET="_blank">OpenHAB</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">
</SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">oder
</SPAN></SPAN></FONT></FONT></FONT><A HREF="http://thethingsystem.com/" TARGET="_blank">The
Thing System</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">
</SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">zu
sein.</SPAN></SPAN></FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; line-height: 100%"><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">ioBroker
ist der Nachfolger von &bdquo;</SPAN></SPAN></FONT></FONT></FONT><A HREF="http://ccu.io/">CCU.IO</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">&ldquo;</SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">,
ein in der deutschen Homematic-Community recht erfolgreiches Projekt.
ioBroker wird seinen Vorteil auch aus Fehlern in den CCU.IO Konzepten
ziehen, viele Dinge werden wesentlich besser von Grund auf neu
angegangen, aber viele Konzepte und viel Code von CCU.IO wird auch
wiederverwendet werden k&ouml;nnen, alle verf&uuml;gbaren
CCU.IO-Addons (&quot;yahui&quot;, &quot;DashUI&quot;, &quot;ScriptGUI&quot;,
...) und alle CCU.IO-Adapter k&ouml;nnen mit vertretbarem Aufwand auf
ioBroker portiert werden.</SPAN></SPAN></FONT></FONT></FONT></P>
<H4 CLASS="western" ALIGN=JUSTIFY STYLE="margin-top: 0cm; margin-bottom: 0.2cm; font-style: normal; line-height: 100%">
<BR><BR>
</H4>
<H4 CLASS="western" ALIGN=JUSTIFY STYLE="margin-top: 0cm; margin-bottom: 0.2cm; font-style: normal; line-height: 100%">
<FONT COLOR="#333333"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Betriebssystem
und Hardware</B></FONT></FONT></FONT></H4>
<P STYLE="margin-bottom: 0.2cm; line-height: 100%"><A HREF="https://github.com/iobroker/ioBroker.nodejs/">ioBroker.nodejs</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal"><SPAN STYLE="background: transparent">
sollte auf jeder Hardware und Betriebssystem laufen, auf dem </SPAN></SPAN></SPAN></FONT></FONT></SPAN></FONT><A HREF="http://nodejs.org/">Node.js</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal"><SPAN STYLE="background: transparent">
l&auml;uft </SPAN></SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">(ARM,
x86, Windows, Linux, OSX). </SPAN></SPAN></FONT></FONT></FONT>
</P>
<P STYLE="margin-bottom: 0.2cm; font-style: normal; font-weight: normal; line-height: 100%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Da
ioBroker f&uuml;r jede Adapterinstanz einen neuen Node.js-Prozess
startet, wird das zur Verf&uuml;gung stehende RAM zum limitierenden
Faktor. Der ben&ouml;tigte Footprint eines einzelnen Adapters liegt
bei etwa 10-60MB.</FONT></FONT></FONT></P>
<P STYLE="margin-bottom: 0.2cm; line-height: 100%"><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Ein
x86 oder ARM basierendes System wie </SPAN></SPAN></FONT></FONT></FONT><A HREF="http://www.bananapi.org/p/product.html">BananaPi</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal"><SPAN STYLE="background: transparent">
</SPAN></SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">oder
</SPAN></SPAN></FONT></FONT></FONT><A HREF="http://www.exp-tech.de/Mainboards/ARM/Cubietruck.html">Cubietruck</A><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal"><SPAN STYLE="background: transparent">
mit einem </SPAN></SPAN></SPAN></FONT></FONT></SPAN></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Debian
Linux als Betriebssystem wird empfohlen.</SPAN></SPAN></FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; font-style: normal; font-weight: normal; line-height: 100%">
<BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; font-style: normal; line-height: 100%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Adapter</B></FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; line-height: 100%"><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">&Uuml;ber
sogenannte &quot;Adapter&quot; kommuniziert ioBroker mit
unterschiedlichsten Systemen, aus dem Bereich Smart Home z.B. mit
HomeMatic, KNX, FS20 und EnOcean, aus dem Bereich Home Entertainment
mit Sonos-Systemen, Dreamboxen, diversen AV-Receivern und SmartTVs,
mit unterschiedlichsten Webservices und diverser Software wie z.B.
MySQL oder Graphite.</SPAN></SPAN><B> </B></FONT></FONT></FONT>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; line-height: 100%"><BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.2cm; line-height: 100%"><BR><BR>
</P>
<TABLE WIDTH=928 BORDER=0 CELLPADDING=2 CELLSPACING=0>
	<COL WIDTH=152>
	<COL WIDTH=643>
	<COL WIDTH=121>
	<THEAD>
		<TR BGCOLOR="#ffffff">
			<TH WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><B>Adapter</B></P>
			</TH>
			<TH WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><B>Beschreibung</B></P>
			</TH>
			<TH WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<B>Status</B></P>
			</TH>
		</TR>
	</THEAD>
	<TBODY>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>system
				services</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/adapter/admin/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">admin</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Das
				user interface zur Verwaltung von ioBroker. Bequemes installieren
				und update von Adaptern, verwalten, konfigurieren von
				Adapterinstanzen und mehr</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/adapter//history/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">history</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Loggen
				der Zust&auml;nde von Datenpunkten. Automatische L&ouml;schung
				von &auml;lteren Daten nach Zeit, sowie Speicherung bei jeder
				Aktualisierung oder nur bei &Auml;nderung kann f&uuml;r jeden
				Datenpunkt einzeln konfiguriert werden.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/adapter//legacy/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">legacy</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://ccu.io/">CCU.IO</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">-</SPAN></SPAN></FONT>kompatibler
				Webserver. Kommt mit &bdquo;<A HREF="http://ccu.io/manual.html#simpleapi">SimpleAPI</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">&ldquo;</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				beta, <FONT COLOR="#ff6600"><FONT SIZE=2>nicht weiter&shy;entwic&shy;kelt</FONT></FONT></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.socketio"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">socketio</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://socket.io/">Socket.io</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>Server</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				beta</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/web/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">web</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://expressjs.com/">Express</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>basierter webserver</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				beta</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/web/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">websocket</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://expressjs.com/">Express</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">un</SPAN></SPAN></FONT><FONT COLOR="#000000">d</FONT>
				<A HREF="http://socket.io/">Socket.io</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>basierter webserver</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				alpha</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>automation</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/smiling-Jack/ioBroker.logic/blob/master/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">logic</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Grafische
				Javascript Entwicklungsumgebung (<A HREF="https://github.com/smiling-Jack/CCU-IO.ScriptGUI">ScriptGUI</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">)</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/javascript/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">javascript</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Javascript
				und CoffeeScript script engine. 
				</P>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Javascripts/Node.js
				asynchrone Programmierung nutzen mit komfortablen Methoden um
				events und schedule events zu subscriben mit eleganten
				scheduling-features.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><SPAN STYLE="font-weight: normal">beta</SPAN></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">virtual</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Map
				states into virtual namespaces and apply basic rules on the
				mappings (average, sum, min, max, offset, factor, toggle,
				timeout, history pattern matching and more).</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">scenes</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Create
				and sequence scenes</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">trigger</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Trigger
				simple actions, scenes or scripts by state change pattern
				recognition (&quot;reverse-scenes&quot;)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">python</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Python
				script engine</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">php</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">PHP
				script engine</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152 HEIGHT=13></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>user
				interfaces</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.mobile">mobile</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>
				</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://jquerymobile.com/">jQuery
				Mobile</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>basiertes User Interface (Nachfolger von
				<A HREF="https://github.com/hobbyquaker/yahui">yahui</A>)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				alpha</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.vis"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">vis</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Template
				basiertes HTML5 User Interface (Nachfolger von <A HREF="https://github.com/hobbyquaker/DashUI">DashUI</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				&ndash;</SPAN></SPAN></FONT> das erfolgreicheUI-Builder-Framework
				von <A HREF="http://ccu.io/">CCU.IO</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">.</SPAN></SPAN></FONT>
				Hier gibt es <A HREF="http://dashui.ccu.io/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">DashUI
				Demos</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.slim"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">slim</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Einfache
				javascript library um custom User Interfaces mit HTML  zu
				erstellen (ehemals <A HREF="https://github.com/hobbyquaker/SlimUI">SlimUI</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152 HEIGHT=14></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>home
				automation</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/hobbyquaker/ioBroker.cul"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">cul</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Verschiedene
				Funk-Ger&auml;te( <A HREF="http://www.elv.de/fs20-funkschaltsystem.html">FS20</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">,</SPAN></SPAN></FONT>
				<A HREF="http://www.eq-3.de/max-heizungssteuerung.html">MAX!</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">,</SPAN></SPAN></FONT>
				FHT, HMS, ...) mittels <A HREF="http://busware.de/tiki-index.php?page=CUL">CUL</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">/</SPAN></SPAN></FONT><A HREF="http://busware.de/tiki-index.php?page=COC">COC</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">und</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><A HREF="http://culfw.de/">culfw</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">ansteuern.</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				alpha</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.artnet"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">artnet</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://en.wikipedia.org/wiki/DMX512">DMX512</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">-
				Ger&auml;te</SPAN></SPAN></FONT> &uuml;ber <A HREF="http://en.wikipedia.org/wiki/Art-Net">Art-Net</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>(B&uuml;hnenbeleuchtung: LED RGB Lampen und
				Effekte, Dimmer und Schalter, Lauflicht, Nebelmaschinen und
				vieles mehr ansteuern.)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				alpha</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">digital</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.digitalstrom.com/">DigitalSTROM</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Ger&auml;te</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">ansteuern</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">EnOcean</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">EnOcean
				Ger&auml;te &uuml;ber <A HREF="http://www.element14.com/community/docs/DOC-55169/l/enocean-pi-transforms-raspberry-pi-into-a-wireless-gateway?CMP=PRR-GLO-13-0042">EnOcean
				Pi</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">ansteuern</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.hm-rpc"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">hm-rpc</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.homematic.com/">Homematic</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>XML-RPC. Homematic Ger&auml;te &uuml;ber die
				 Bidcos-Schnittstellen (unbegrenzte Anzahl von CCUs,
				<A HREF="https://github.com/ioBroker/ioBroker/blob/master">RF-LAN-Adapter</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">mit</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT> rfd und <A HREF="http://homegear.eu/">Homegear</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">)
				</SPAN></SPAN></FONT>steuern.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.hm-rega"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">hm-rega</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Auslesen
				der Homematic CCU1 oder <A HREF="http://www.eq-3.de/produkt-detail-zentralen-und-gateways/items/homematic-zentrale-ccu-2.html">CCU2</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>Logikschicht &quot;ReGaHSS&quot; (ben&ouml;tigt
				hm-rpc)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.hue"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">hue</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Steuern
				von</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><A HREF="http://www.meethue.com/">Philips
				Hue</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>LED Lampen und Stripes, Smartlink f&auml;hig
				zu LivingColors und LivingWhites</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">homeeasy</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.elro.eu/en/produkte/cat/home-automation/home-easy-next"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Home
				easy</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/GermanBluefox/ioBroker.homepilot"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">homepilot</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://homepilot.rademacher.de/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Rademacher
				Homepilot</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.knx"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">knx</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.knx.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">KNX</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">maxcube</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Steuerung
				von</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><A HREF="http://www.eq-3.de/max-heizungssteuerung.html">MAX!</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">&uuml;ber
				den</SPAN></SPAN></FONT> MAX! Cube</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">modbus</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.modbus.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Modbus</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/GermanBluefox/ioBroker.z-wave"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">z-wave</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.z-wave.com/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Z-Wave</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>home
				entertainment</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">dream</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.dream-multimedia-tv.de/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Dreambox</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.irtrans"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">irtrans</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.irtrans.de/de/index.php">IRTrans</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>Senden und empfangen von infrarot Befehlen</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.lirc"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">lirc</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.lirc.org/">LIRC</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Senden
				und empfangen von infrarot Befehlen</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.mpd"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">mpd</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.musicpd.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">mpd</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.onkyo"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">onkyo</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Onkyo
				AV Receiver</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">plex</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://plex.tv/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Plex</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.sonos"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">sonos</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.sonos.com/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Sonos</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">xbmc</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://xbmc.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">XBMC</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">...</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">...several
				TVs and AV Receivers (Pioneer, Onkyo, Yamaha, Samsung, ...)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>messaging</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.email"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">email</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Versenden
				von eMails</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.imap"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">imap</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">ioBroker
				&uuml;ber emails in Klartext steuern mittels imap Protokoll</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">growl</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://growl.info/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Growl</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">nma</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.notifymyandroid.com/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Notify
				My Android</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.pushover"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">pushover</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://pushover.net/">Pushover</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Nachrichten
				verschicken</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.pushbullet"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">pushbullet</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://www.pushbullet.com/">Pushbullet</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Nachrichten
				verschicken</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>generic
				protocols</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.mqtt"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">mqtt</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://mqtt.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">MQTT</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.ping"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">ping</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">&quot;ping&quot;
				nutzen um konfigurierte IP-Adressen abzufragen.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.rest"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">rest</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://de.wikipedia.org/wiki/Representational_State_Transfer">REST</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">kompatible</SPAN></SPAN></FONT>
				API</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.snmp"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">snmp</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">SNMP</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.telnet"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">telnet</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Telnet
				Client. Mit einem Server verbinden und Daten senden und
				empfangen.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/GermanBluefox/ioBroker.xmpp"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">xmpp</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://en.wikipedia.org/wiki/XMPP"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">XMPP</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">xpl</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://xplproject.org.uk/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">xPL</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>smart
				metering</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/hobbyquaker/iobroker.b-control-em"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">b-control-em</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.b-control.com/fileadmin/Webdata/b-control/Uploads/Energiemanagement_PDF/EM300_Datenblatt_rev_100.pdf"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">B-Control
				Energy Manager</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">plugwise</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.plugwise.com/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Plugwise</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>external
				software</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.nodejs/blob/master/history/README.md"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">graphite</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Gro&szlig;e
				Mengen History-Daten Manage verwalten und grafisch aufarbeiten
				mit <A HREF="http://graphite.wikidot.com/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Graphite</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.nagios"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">nagios</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Offer
				selected objects as&nbsp;<A HREF="http://www.nagios.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Nagios</SPAN></SPAN></FONT></A>/<A HREF="https://www.icinga.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Icinga</SPAN></SPAN></FONT></A>&nbsp;checks
				with optional performance data, include nagios hosts as ioBroker
				objects</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2015</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>weather</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.dwd"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">dwd</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Wetterwarnungen
				des <A HREF="http://www.dwd.de/">DWD</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">abrufen
				und anzeigen </SPAN></SPAN></FONT><FONT COLOR="#000000">(nur</FONT>
				Deutschland)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.yr"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">yr</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">48h
				Wettervorhersagen von <A HREF="http://yr.no/">yr.no</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">abrufen</SPAN></SPAN></FONT><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>(weltweit)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				<STRONG><B>beta</B></STRONG></P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>hardware</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">arduino</P>
			</TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.gpio"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">gpio</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">GPIOs,
				SPI, I2C und 1-Wire auf Raspberry Pi, Banana Pi, Cubietruck, &hellip;
				benutzen</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">owfs</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">1-Wire
				Ger&auml;te &uuml;ber (<A HREF="http://owfs.org/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">http://owfs.org/</SPAN></SPAN></FONT></A>)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">piface</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.piface.org.uk/">PiFace</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">benutzen</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">tessel</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://tessel.io/">Tessel</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><A HREF="https://tessel.io/modules">Module</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT><FONT COLOR="#000000"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">benutzen</SPAN></SPAN></FONT></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152></TD>
			<TD WIDTH=643></TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152></TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><STRONG><B>sonstiges</B></STRONG></P>
			</TD>
			<TD WIDTH=121></TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.fritz"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">fritz</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://avm.de/produkte/fritzbox/"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">FRITZ!Box</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned ?</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.geofency"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">geofency</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="http://www.geofency.com/">Geofency</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>webhooks empfangen</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned 2014</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/ioBroker/ioBroker.ical"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">ical</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">iCal/VCALENDAR
				Daten abrufen und anzeigen</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				alpha</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">noble</P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Bluetooth
				Niedrigenergieger&auml;te mit <A HREF="https://github.com/sandeepmistry/noble">noble</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>(<A HREF="http://www.parrot.com/flowerpower">Parrot
				Flower Power</A><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">
				</SPAN></SPAN></FONT>, ...)</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#ffffff">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.text-commands"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">text-commands</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">ioBroker
				mit Klartextbefehlen steuern, wie &quot;Mach das aLicht im
				Wohnzimmer an&quot;. Wird von anderen Adaptern benutzt.</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				planned</P>
			</TD>
		</TR>
		<TR BGCOLOR="#f8f8f8">
			<TD WIDTH=152>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm"><A HREF="https://github.com/iobroker/ioBroker.sayit"><FONT COLOR="#4183c4"><SPAN STYLE="text-decoration: none"><SPAN STYLE="background: transparent">Sayit</SPAN></SPAN></FONT></A></P>
			</TD>
			<TD WIDTH=643>
				<P STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">Text
				to speech Adapter</P>
			</TD>
			<TD WIDTH=121>
				<P ALIGN=CENTER STYLE="border: 1px solid #dddddd; padding: 0.16cm 0.34cm">
				Sayit</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P ALIGN=LEFT STYLE="margin-bottom: 0.2cm; line-height: 100%"><BR><BR>
</P>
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