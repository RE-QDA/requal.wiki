Na stránce `Report` naleznete několik modulů zvyšujících výzkumnickou reflexivitu a transparenci kódování. Tyto moduly fungují pouze ve webové verzi reQualu, protože ta umožňuje kódování vícero kodéry a jejich srovnání.

První záložka `Summary` poskytuje přehled o množství označených segmentů jednotlivými kódy v jednotlivých dokumentech. Pokud bychom chtěli vědět, jak často a kde použila kódy určitá kodérka, vybereme pouze jí v nabídkce Select users. Podobně můžeme omezit výběr jen na určité kódy nebo dokumenty v případě, že jich je hodně a celková tabulka je příliš rozsáhlá.

![image](https://github.com/RE-QDA/requal/assets/54745940/aa384d03-72ed-440c-8d8d-c33e869d23aa)

Záložka Agreement nabízí možnost zviditelnění shody mezi kódy, kodéry a jejich atributy. Když rozbalíme nabídku Select metrics, máme na výběr dvě sady kontrol. První ukazuje shodu spočítanou na základě počtu překrývajících se písmen (znaků), druhý shodu na základě překryvu označených segmentů bez ohledu na počet znaků (segment). Výpočet je proveden pomocí [Jaccardova koeficientu podobnosti](https://en.wikipedia.org/wiki/Jaccard_index), který se vypočítá jako poměr počtu shodně kódovaných znaků vůči počtu všech kódovaných znaků.

Rozdíl mezi shodou ve znacích a shodnou v segmentech si můžeme ukázat na příkladu:
Kodérka A označí: Ale prostě já, u mě je ten problém, že já pivo nepiju, mně nechutná. (55 znaků)
Kodérka B označí: Ale prostě já, u mě je ten problém, že já pivo nepiju, mně nechutná. Alkoholik nejsem. (71 znaků)
Shoda ve znacích bude 0.77 podle výpočtu 55/(55+71-55) = 0.77
Shoda v segmentech bude 1.00 podle výpočtu 1/(1+1-1) = 1. 
Z příkladu je zřejmé, že 
V reálných případech je shoda v segmentech nižší, protože ne všechny segmenty jsou kódovány všemi kodéry stejně. 





