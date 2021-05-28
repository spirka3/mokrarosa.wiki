## Ako manipulovať s robotom
Hneď za podzravom v konzole píše, že stlačením klávesy U napojíte zdroj robota cez USB, to znamená, že pôjde aj bez bateriek.
USB nedokáže vyprodukovať takú silu ako baterky, ale hodí sa to ak potrebujete mať zapnutého robota a nemáte k dispozícii nabité baterky.

Okrem stlačenia klávesy U robot reáguje aj na ďalšie iné príkazy. Po stlačení klávesy h, sa zobrazia všetky dostupné možnosti.

Existujú tri módy a to...
control mode: 
edit mode:
debug mode:

Control mode. 
Hit E for edit mode.
 1: forward
 2: backward
 3: right
 4: left
 5: lift oponent
 6: lay down (cube)
 7: roll over (safe)
 0: switch auto cube
 8: switch auto safe
Initial position: *
Position 90: 9

Play the sequence: /
Repetitive play: \
Play eeprom seq: t g b

Ultrasonic ON/OFF: u
Battery level (*100 V): B

Klávesy 1 až 7, * a 9 slúžia na základné pohyby

x,y slúžia na vytvoriť vlastných pohybou pomocou sekvencie príkazov.
Tie sa dajú naklikat v edit mode, do ktoreho sa dostanete stlacenim klavesy E.




edit mode:
debug mode:

TODO doc
Ovladanie choreografie

TODO add
zlepsit vypis: 1 ... q
press h for help dat hned na zaciatok
zvyraznit v akom mode sa nachazdam

TODO doc
#define LF1 0
#define LB1 1
#define RF1 2
#define RB1 3
#define LF2 4
#define LB2 5
#define RF2 6
#define RB2 7

TODO add ↑↓
char pluskey[] = {'q', 'w', '3', '4', 'a', 'x', 'c', 'f'};
char minuskey[] = {'1', '2', 'e', 'r', 'z', 's', 'd', 'v'};

TODO doc
  -     +
↑ 1 ... q ↓ LF1
↑ z ... a ↓ LF2
↑ s ... x ↓ LB1
↑ 2 ... w ↓ LB2
↓ e ... 3 ↑ RF1  
↓ d ... c ↑ RF2
↓ v ... f ↑ RB1
↓ r ... 4 ↑ RB2


TODO add
char key_step_plus = '+';  ADD ↑
char key_step_minus = '-'; ADD ↓