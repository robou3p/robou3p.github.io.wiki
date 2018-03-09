### Opis

Robot vozi v kvadratu.

### Koda

<pre>
<font color="#5e6d03">#include</font> <font color="#434f54">&lt;</font><font color="#000000">Robot</font><font color="#434f54">.</font><font color="#000000">h</font><font color="#434f54">&gt;</font>

<font color="#00979c">void</font> <font color="#5e6d03">setup</font><font color="#000000">(</font><font color="#000000">)</font> <font color="#000000">{</font>
 &nbsp;<font color="#000000">robot</font><font color="#434f54">.</font><font color="#000000">beep</font><font color="#000000">(</font><font color="#000000">440</font><font color="#434f54">,</font> <font color="#000000">100</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#5e6d03">while</font><font color="#000000">(</font><font color="#434f54">!</font><font color="#000000">robot</font><font color="#434f54">.</font><font color="#000000">buttonPressed</font><font color="#000000">(</font><font color="#000000">)</font><font color="#000000">)</font><font color="#000000">;</font>
<font color="#000000">}</font>

<font color="#00979c">void</font> <font color="#5e6d03">loop</font><font color="#000000">(</font><font color="#000000">)</font> <font color="#000000">{</font>
 &nbsp;<font color="#000000">robot</font><font color="#434f54">.</font><font color="#000000">go</font><font color="#000000">(</font><font color="#000000">FORWARD</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47; vozi naravnost</font>
 &nbsp;<font color="#d35400">delay</font><font color="#000000">(</font><font color="#000000">2000</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47; dve sekundi</font>
 &nbsp;<font color="#000000">robot</font><font color="#434f54">.</font><font color="#000000">rotate</font><font color="#000000">(</font><font color="#000000">TORIGHT</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47; zavijaj desno</font>
 &nbsp;<font color="#d35400">delay</font><font color="#000000">(</font><font color="#000000">600</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47; 0.6 sekunde</font>
<font color="#000000">}</font>

</pre>

### Poglej tudi

[robot.drive()](https://github.com/robou3p/robou3p.github.io/wiki/robot.drive())