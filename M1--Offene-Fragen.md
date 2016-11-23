* Ist Small Blind = 1/2 Big Blind (oder ist das nur üblich, aber nicht vorgeschrieben)? ist üblich
* Dealer Bestimmung: High Card oder Random? erstmal random :D
* Ante? können wir gerne machen :D 
* Wenn die Person weniger Geld als die Blinds hat, was passiert mit den Blinds? nur das was sie selbst gesetzt haben 
* Kommen die Blinds komplett in einen All-In-Blind-Sidepot?
* Wird das Guthaben zur Spielzeit generiert?
Kurze Begründung: Angenommen Spieler X steigt im Flop aus und hat $200 im Pot. Im River wurde ein Side Pot eröffnet, sodass der Main Pot 400$ als Value hat. Werden die 200$ Differenz, die Spieler X hat, durch Andere aufgefüllt oder nicht? - der pot wird dicht gemacht und nicht weiter aufgefüllt
* 2 Spieler aktiv, einer geht All In, was passiert? Showdown mit offenen Karten? (der andere könnte nur noch callen) es kommt gleich zum showdown!
* Was passiert wenn in Setzrunde X jemand All-In geht und in Setzrunde X+1 ALLE folden? es kommt zu einem showdown gezwungen, es können dann nicht alle folden 
* Wird Side Pot komplett gefüllt, oder nur pro Person? redundant
* Bei 2 Personen: Beginnt in jeder Setzrunde der Dealer? Nur im Preflop
* Wenn es mehr Gewinner gibt und pot % winners != 0 ? Ins casino, oder der links vom SB
Lösung: Jedem das abgerundete Geld geben und dann Liste vom SmallBlind runter gehen 
if(table.GetMoney() > 0)
{ 
actualPlayer.IncreaseMoney(1); 
table.DecreaseMoney(1); 
}