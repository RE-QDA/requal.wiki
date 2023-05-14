## Jak nainstalovat reQual
Chcete-li používat reQual, musíte mít na svém počítači nainstalovaný a spuštěný[ jazyk R](https://www.r-project.org/). Budete také potřebovat webový prohlížeč s podporou JavaScriptu (tj. některý ze standardních prohlížečů, jako je Firefox, Chrome nebo Safari).
Program reQual lze nainstalovat dvěma způsoby - prostřednictvím konzole R nebo RStudia. Nezkušeným uživatelům doporučujeme použít RStudio.

## Windows (přes RStudio)

**Krok první.** Nainstalujte R. Přejděte na stránku _https://cran.r-project.org/bin/windows/base/_ a klikněte na `Stáhnout R pro Windows`. Stáhněte soubor a spusťte jej.

![image7](https://user-images.githubusercontent.com/101122661/198823997-4768df7b-883a-438d-bb43-1208b3a16859.png)

Během instalace můžete souhlasit se všemi výchozími možnostmi nebo si instalaci přizpůsobit podle svých potřeb. 

**Krok druhý.** Nainstalujte RStudio. Přejděte na stránku [www.rstudio.com](http://www.rstudio.com/) a stáhněte si bezplatnou verzi pro stolní počítače.

![image8](https://user-images.githubusercontent.com/101122661/198823998-95077cd7-4b47-40d4-8b22-b7b17dcf88fa.png)

Po stažení nainstalujte Rstudio a spusťte jej.

**Třetí krok.** Nainstalujte program reQual. Přejděte na stránku _https://github.com/RE-QDA/requal/releases_
Klikněte na nejnovější verzi a poté sjeďte dolů na konec tabulky a stáhněte si komprimovaný balíček, např. requal_0.9.1.tar.gz.

![image1](https://user-images.githubusercontent.com/101122661/198823966-ffe35417-2b91-44e8-8781-0142367a620c.png)

V konzoli RStudia nainstalujte balíček remotes příkazem `install.packages("remotes")`.
Dále nainstalujte balíček requal spuštěním příkazu `remotes::install_local(file.choose())` a vyberte stažený soubor.

![image6](https://user-images.githubusercontent.com/101122661/198823995-e1e14baa-3192-4b4e-9857-7cea21cf5f53.png)

Pokud budete vyzváni k aktualizaci balíčků, proveďte aktualizaci "All" (zadejte 1). 

![image3](https://user-images.githubusercontent.com/101122661/198823986-24d6ac69-645e-4bd6-90f7-01d5981fd2bd.png)

Instalace může trvat několik minut, protože je nutné stáhnout a nainstalovat řadu balíčků. Po dokončení instalace se zobrazí poslední řádek: _* DONE (requal)_

**Krok čtvrtý.** Spusťte reQual z konzole RStudia následujícím příkazem: `requal::run_app(options = list("launch.browser"))`

![image4](https://user-images.githubusercontent.com/101122661/198823989-45049fcd-1475-4581-85f8-ff1f707db457.png)

## Windows (přes konzoli R)
**Krok první**. Nainstalujte R. Přejděte na stránku https://cran.r-project.org/bin/windows/base/ a klikněte na _Download R for Windows_. Stáhněte soubor a spusťte jej.

![image7](https://user-images.githubusercontent.com/101122661/198823997-4768df7b-883a-438d-bb43-1208b3a16859.png)

Během instalace můžete souhlasit se všemi výchozími možnostmi nebo si instalaci přizpůsobit podle svých potřeb. Po dokončení spusťte R z nabídky Windows. Zobrazí se konzole R.

![image9](https://user-images.githubusercontent.com/101122661/198823999-a357ee0b-81a8-4a59-9126-1933e9acfd84.png)
**Krok druhý.** Nainstalujte reQual. Přejděte na stránku _https://github.com/RE-QDA/requal/releases_

Klikněte na nejnovější verzi a poté sjeďte dolů na konec tabulky, stáhněte komprimovaný balíček, např. requal_0.5.4.tar.gz.

![image1](https://user-images.githubusercontent.com/101122661/198823966-ffe35417-2b91-44e8-8781-0142367a620c.png)

V konzoli R nainstalujte balíček remotes zadáním příkazu `install.packages("remotes")` a stisknutím klávesy Enter.

![image10](https://user-images.githubusercontent.com/101122661/198824000-f182cb9b-dcbb-4bce-8317-cd29ad6ade56.png)

Pokud se zobrazí dialogové okno, klikněte na Ano nebo přizpůsobte instalaci.
Nainstalujte balíček requal příkazem `remotes::install_local(file.choose())` a vyberte stažený soubor.

![image2](https://user-images.githubusercontent.com/101122661/198823973-7f42c59f-afe8-49f3-8135-325d52061c54.png)

Instalace může trvat několik minut, protože je nutné stáhnout a nainstalovat několik balíčků. Po dokončení instalace se zobrazí poslední řádek: _* DONE (requal)_

**Třetí krok.** Spusťte reQual z konzole R následujícím příkazem: `requal::run_app(options = list("launch.browser"))`

![image5](https://user-images.githubusercontent.com/101122661/198823993-79978f5b-7269-4a50-a3d3-846c9df2f3d8.png)