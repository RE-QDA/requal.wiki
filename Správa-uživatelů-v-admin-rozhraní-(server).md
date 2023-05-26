Správa uživatelů je implementována v modulu správce. Chcete-li se k němu dostat, přihlaste se jako správce a klikněte na ikonu ozubeného kola v levém dolním rohu obrazovky. Tím se zobrazí správa uživatelů, kde můžete vidět všechny uživatele. Všimněte si, že správcem je pouze jeden uživatel, což je doporučený postup.
![admin-mode-entry](https://github.com/RE-QDA/requal/assets/54745940/b3ccfddf-e9fd-4125-8bcb-b24b16c075fe)

Chcete-li přidat nového uživatele, klikněte na modrý pruh označený jako `Add user`. 
![add-user](https://github.com/RE-QDA/requal/assets/54745940/f6b204e8-6ca2-42af-a43c-2df9676c2636)


V otevřeném okně vyplňte přihlašovací jméno uživatele. Pokud chcete uživatele časově omezit, zadejte také data, jinak je smažte. Zrušte zaškrtnutí políčka admin, vyplňte pořadové číslo (ID), což je číslo o jednu jednotku vyšší než číslo posledního uživatele. Zadejte jméno uživatele,. Zadání e-mailové adresy je nepovinné.
Pokud bude uživatel zároveň správcem projektu, tj. bude moci vytvářet a mazat projekty, zadejte do pole `Project admin` hodnotu TRUE (pravda); pokud ne, zadejte hodnotu False (nepravda). Můžete použít předvyplněné heslo nebo zadat vlastní. Nakonec vyberte, zda si uživatel bude muset po prvním přihlášení změnit heslo.

![user-info](https://github.com/RE-QDA/requal/assets/54745940/315ad19c-b075-49a8-aa15-0d64fcaafa24)

Pokud jste hotovi, klikněte na tlačítko `Confirm new user` a nový uživatel bude vytvořen.

V tomto modulu můžete také uživatele z reQualu odebrat. Uvědomte si, že pokud odstraníte posledního uživatele, musí mít další nový uživatel vyšší ID než odstraněný, aby se zabránilo existenci dvou uživatelů se stejným ID v databázi. V níže uvedené tabulce můžete změnit nebo obnovit hesla. 
Kliknutím na tlačítko editovat můžete upravit profil uživatele.

Chcete-li opustit modul správce, najeďte myší na ikonu plus v levém dolním rohu a klikněte na možnost `Go to application` nebo `Logout`. Doporučujeme odhlášení a nové přihlášení a zakládání projektů jako konkrétní uživatel, nikoliv admin.