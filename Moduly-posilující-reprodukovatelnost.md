Na stránce `Report` naleznete několik modulů zvyšujících výzkumnickou reflexivitu a transparenci kódování. Tyto moduly fungují pouze ve webové verzi reQualu, protože ta umožňuje kódování vícero kodéry a jejich srovnání.

## Summary
První záložka `Summary` poskytuje přehled o množství označených segmentů jednotlivými kódy v jednotlivých dokumentech. Pokud bychom chtěli vědět, jak často a kde použila kódy určitá kodérka, vybereme pouze jí v nabídkce Select users. Podobně můžeme omezit výběr jen na určité kódy nebo dokumenty v případě, že jich je hodně a celková tabulka je příliš rozsáhlá.

![image](https://github.com/RE-QDA/requal/assets/54745940/aa384d03-72ed-440c-8d8d-c33e869d23aa)

## Agreement
Záložka `Agreement` nabízí možnost zviditelnění shody mezi kódy, kodéry a jejich atributy. Když rozbalíme nabídku `Select metrics`, máme na výběr dvě sady kontrol. První ukazuje shodu spočítanou na základě počtu překrývajících se písmen (znaků), druhý shodu na základě překryvu označených segmentů bez ohledu na počet znaků (segment). Výpočet je proveden pomocí [Jaccardova koeficientu podobnosti](https://en.wikipedia.org/wiki/Jaccard_index), který se vypočítá jako poměr počtu shodně kódovaných znaků vůči počtu všech kódovaných znaků.

Rozdíl mezi shodou ve znacích a shodnou v segmentech si můžeme ukázat na příkladu:

* Kodérka A označí: Ale prostě já, u mě je ten problém, že já pivo nepiju, mně nechutná. (55 znaků)  
* Kodérka B označí: Ale prostě já, u mě je ten problém, že já pivo nepiju, mně nechutná. Alkoholik nejsem. (71 znaků)

Shoda ve znacích bude 0.77 podle výpočtu 55/(55+71-55) = 0.77  
Shoda v segmentech bude 1.00 podle výpočtu 1/(1+1-1) = 1.00 

* Kodérka A označí: Ale prostě já, u mě je ten problém, že já pivo nepiju, mně nechutná. (55 znaků)  
* Kodérka B označí: Ale prostě já, u mě je ten problém, že já pivo nepiju, (...) Alkoholik nejsem. (43 + 16 = 59 znaků)

Shoda ve znacích bude 0.77 podle výpočtu 43/(55+59-43) = 0.61  
Shoda v segmentech bude 1.00 podle výpočtu 1/(1+2-1) = 0.50

Z příkladů vidíme, že každé kritérium je citlivé na jiné vlastnosti kódování. Zatímco počet společných znaků je spíše mechanická míra shody, společné segmenty více odrážejí významovou složku čtení dat.

### Total overlap [character]
Spočítá celkovou shodu kódování ve znacích ve všech dokumentech pro vybrané kodéry. Shoda je vážená, aby zohledňovala ???

### Overlap by code [character]
Spočítá shodu kodování ve znacích ve všech dokumentech pro jednotlivé kódy a pro vybrané kodéry. Shoda je vážená, aby zohledňovala ???

### Overlap by coder [character]
Zobrazí heatmapu, ve které jsou porovnány dvojice kodérů na základě jejich shody ve znacích ve všech dokumentech a všech kódech. Čím je barva světlejší, tím je shoda vyšší.

### Overlap by coder and code [character] 
Zobrazí heatmapu pro každý kód zvlášť, ve kterých jsou porovnány dvojice kodérů na základě jejich shody ve znacích ve všech dokumentech. Čím je barva světlejší, tím je shoda vyšší.







