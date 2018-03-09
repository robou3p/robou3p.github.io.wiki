### Opis

Robot vozi v kvadratu tako, da se vozi nekaj časa naravnost in nekaj časa rotira. To potem ponavlja v neskončni zanki `loop`. Uporabljeni so naslednji klici funkcij.

`robot.go(FORWARD);` - ukaz za vožnjo naravnost: robot se bo vozil naravnost, dokler ne zamenjamo ukaza

`delay(2000);` - čakanje dve sekundi, med katerima se vozi naravnost

`robot.rotate(TORIGHT);` - ukaz za zavijanje desno

`delay(600);` - čakanje 0.6 sekunde: v tem času robot rotira desno

### Koda

<pre>
<font color="#5e6d03">#include</font> <font color="#434f54">&lt;</font><font color="#000000">Robot</font><font color="#434f54">.</font><font color="#000000">h</font><font color="#434f54">&gt;</font>

<font color="#00979c">void</font> <font color="#5e6d03">setup</font><font color="#000000">(</font><font color="#000000">)</font> <font color="#000000">{</font>
<font color="#000000">}</font>

<font color="#00979c">void</font> <font color="#5e6d03">loop</font><font color="#000000">(</font><font color="#000000">)</font> <font color="#000000">{</font>
 &nbsp;<font color="#000000">robot</font><font color="#434f54">.</font><font color="#000000">go</font><font color="#000000">(</font><font color="#000000">FORWARD</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47; vozi naravnost</font>
 &nbsp;<font color="#d35400">delay</font><font color="#000000">(</font><font color="#000000">2000</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47; dve sekundi</font>
 &nbsp;<font color="#000000">robot</font><font color="#434f54">.</font><font color="#000000">rotate</font><font color="#000000">(</font><font color="#000000">TORIGHT</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47; zavijaj desno</font>
 &nbsp;<font color="#d35400">delay</font><font color="#000000">(</font><font color="#000000">600</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47; 0.6 sekunde</font>
<font color="#000000">}</font>

</pre>

### Poglej tudi

[robot.go()](https://github.com/robou3p/robou3p.github.io/wiki/robot.go())