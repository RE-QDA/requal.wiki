## Po dokončení kódování 

Kódované segmenty na obrazovce `Analýza`.
* Ve střední části obrazovky vidíte kódované segmenty.
* V pravé části najdete tři filtry. Textové segmenty můžete filtrovat podle kódu, kategorie kódů nebo podle dokumentu.

![image13](https://user-images.githubusercontent.com/101122661/198826104-0aaf1fdb-ed0b-4ab2-9c00-aaf9ce2cb1dd.png)

## Práce s filtry

Ve výchozím nastavení jsou vybrány všechny kódy, kategorie a dokumenty, proto jsou zobrazeny všechny kódované segmenty. Klepnutím na položku filtru můžete vybrat jednu položku ze seznamu filtrů. V případě, že chcete vybrat více položek, podržte klávesu `Ctrl` (control) a klikněte na každou položku nebo klikněte a přetáhněte myší nad položkami, které chcete vybrat. reQual nabízí tři filtry:

* Filtr podle kódu
* Filtr podle kategorie
* Filtr podle dokumentu

Pokud chcete vypnout filtry pro kódy nebo kategorie, vyberte prázdnou položku v horní části seznamu. Nezapomeňte zachovat výběr alespoň jednoho dokumentu a jednoho kódu nebo kategorie, aby se zobrazily alespoň nějaké segmenty.

![filters](https://user-images.githubusercontent.com/101122661/199594520-cd47ebae-e88c-4ba5-ae4b-9cea47ee2f24.png)

## Export analýzy

Vybrané segmenty můžete stáhnout kliknutím na tlačítko `CSV` nebo `HTML` ve spodní části stránky. Segmenty budou staženy v souboru spolu s informacemi o dokumentu a kódu. 

![Screenshot 2022-12-30 at 11-33-12 ReQual](https://user-images.githubusercontent.com/54745940/210060979-ef99f3c3-f74f-443a-a7f4-509f12791bbc.png)

Pokud stáhnete soubor HTML, bude mít název report.html a můžete jej otevřít v libovolném webovém prohlížeči. Toto je jeho příklad:

![Screenshot 2022-12-30 at 11-17-28 reQual report](https://user-images.githubusercontent.com/54745940/210061062-fc587bf8-e5d1-4b2a-8012-5bdb7ce1c852.png)

Pokud stáhnete soubor CSV, bude v názvu souboru uvedeno datum a čas exportu, například requal_export-2022-11-26-160754.csv. Pokud chcete soubory CSV prozkoumat nebo upravit, můžete pracovat s několika programy, například MSExcel, Google Sheets, LibreOffice nebo Numbers.


## Analytická tabulka - popis
Jak vidíte, exportovaná tabulka se skládá z pěti sloupců:
* doc_name - v tomto sloupci můžete vyhledat název analyzovaného dokumentu.
* doc_id - identifikace dokumentu v databázi
* code_name - v tomto sloupci jsou uvedeny názvy kódů, které jste použili při analýze
* code_id - identifikace kódu v databázi
* segment_text - nejdůležitější sloupec pro vaši analýzu, protože v něm vidíte segmenty, které jste vybrali pro vybrané kódy nebo kategorie.

![Snímek obrazovky z 2022-12-30 11-39-48](https://user-images.githubusercontent.com/54745940/210061744-87fb4271-3c62-40da-ac08-444b007f2eed.png)



