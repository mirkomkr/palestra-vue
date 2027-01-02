# Errori

| Data | Cosa pensavo | Com'è davvero | Come riconoscerlo |
| --- | --- | --- | --- |
| 30/12/2026 | console.log restituisce il valore | Senza return la funzione restituisce undefined | Se assegno il risultato a una variabile, mi serve return |
| 02/01/2027 | La funzione gira anche senza chiamata, o serve return per chiamarla | La esegue il nome con le parentesi; return decide solo cosa esce | Cerco nome() nel codice |
| 02/01/2027 | Il valore passato è anche quello restituito | Gli argomenti entrano; esce solo ciò che segue return | Guardo cosa c'è dopo return |
| 02/01/2027 | 1.800 o 1,800 significano milleottocento | Il punto è il decimale, la virgola separa gli argomenti: si scrive 1800 | Numeri senza separatori delle migliaia |
| 02/01/2027 | La funzione può prendere il valore da una costante esterna, il parametro non serve | Funziona, ma non è riusabile: il valore va passato come argomento | La provo con un secondo ordine |
| 02/01/2027 | Il nome della funzione da solo la esegue | Serve nome(valore) | Controllo le parentesi |