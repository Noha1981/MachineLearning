# MachineLearning
Hier werde ich meine (Lern-)Projekte zum Machine Learning speichern. 

1. Perzeptron
   Ein einzelnes Neuron am Beispiel von "And" und "Or" Gattern".
   Man kann sich dies als ein einzelnes Neuron vorstellen, welches über seine Dendriden den Input bekommt, verarbeitet und das Ergebnis das Axon und die Aktivierungsfunktion ausgibt. 
   
   Über die Annährung an entsprechende Anpassung der Gewichte lernt das Programm über train() jeweils die Gatter kennen.

   Ein XOR-Gatter ist aufgrund fehlender linearer Separierbarkeit nicht darstellbar.

2. Multilayer Pezeptron
   Am Beispiel eines XOR-Gatters, welches eben nicht linear separierbar ist und somit nicht per Perzeptron gelöst weden kann, ist das Multilayer Perzeptron aufgebaut.

   2 Input -> 3 Hidden Layer -> Output

   Im Grunde besteht der Hiddenlayer im Aufbau aus 3 eigenen Perzeptrons.

   Es wird auch hier deutlich, dass zwar Lösungen gefunden werden. Aber ich habe zuvor bereits den gewünschten Output (XOR) definiert.
   Ein And ließe sich nach dem Training nicht klassifizieren, es bleibt bei dem XOR.
   Soll heißen, einmal trainiert, führt es genau eine Aufgabe aus. Das es nun selbst lernt ist nicht der Fall, obgleich ich mir auch das vorstellen könnte.

