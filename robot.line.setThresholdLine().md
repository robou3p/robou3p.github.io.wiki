### Opis

Nastavi vrednost odčitka, nad katerim upošteva, da pod senzorjem ni več črte.

### Klic

`robot.line.setThresholdLine();`

### Vhodni parametri

`thresholdLine` tipa `int`: Zaznana vrednost. 

### Izhod

Brez.

### Primer kode

```C

```

### Glej tudi


### Opombe
Vrednosti, ki jih senzorji zaznajo se nahajajo med 0 in 1024. Če je črta črna zazna je to majhna vrednost blizu 0, če pa pod senzorjem črte ni pa je to večja vrednost bližje 1024.