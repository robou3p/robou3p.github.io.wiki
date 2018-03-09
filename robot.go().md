### Opis

Funkcija premika robota naravnost. Pri tem nastavi napetosti na obeh motorjih na isto vrednost, ki jo podamo s parametrom funkcije.

### Klic

<pre>
 &nbsp;<font color="#000000">robot</font><font color="#434f54">.</font><font color="#000000">go</font><font color="#000000">(</font><font color="#000000">voltage</font><font color="#000000">)</font><font color="#000000">;</font>
</pre>

### Parametri

Vhodni:

`voltage` - `float` Napetost za motorja.

### Primer kode

<pre>
<font color="#5e6d03">#include</font> <font color="#434f54">&lt;</font><font color="#000000">Robot</font><font color="#434f54">.</font><font color="#000000">h</font><font color="#434f54">&gt;</font>

<font color="#00979c">void</font> <font color="#5e6d03">setup</font><font color="#000000">(</font><font color="#000000">)</font> <font color="#000000">{</font>
<font color="#000000">}</font>

<font color="#00979c">void</font> <font color="#5e6d03">loop</font><font color="#000000">(</font><font color="#000000">)</font> <font color="#000000">{</font>
 &nbsp;<font color="#000000">robot</font><font color="#434f54">.</font><font color="#000000">go</font><font color="#000000">(</font><font color="#000000">FORWARD</font><font color="#000000">)</font><font color="#000000">;</font>
<font color="#000000">}</font>
</pre>

### Glej tudi

robot.motor[].setVoltage()

robot.rotate()

### Opombe

V primeru je uporabljena konstanta `FORWARD`. Za napetost na motorjih je sicer možno uporabiti katerokoli vrednost med -5.0 in 5.0.

Poleg `FORWARD` za naprej so vnaprej predvidene možnosti še `BACKWARD` za nazaj, `TOLEFT` za rotacijo levo in `TORIGHT` za rotacijo desno.