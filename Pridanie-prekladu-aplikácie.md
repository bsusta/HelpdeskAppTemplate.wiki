Pre pridanie prekladu aplikácie pracujeme zo zložky js/translations.

Oficiálne skratky jazykov môžete nájsť napríklad tu: https://www.microsoft.com/resources/msdn/goglobal/default.mspx

Tu treba otvoriť súbor index.js a pridať tam nový riadok po riadku **I18n.translations = {** s oficiálnou skratkou jazyka. Všetky skratky sú oddelené čiarkou. 

Následne pridajte pred prvý riadok súboru nový riadok **import [skratkaJazyka] from './[skratkaJazyka]';** kde namiesto **[skratkaJazyka]** zadajte vašu skratku. Uložte súbor. 

Následne vytvorte kópiu zložky existujúceho jazyka (v zložke translations) ktorému rozumiete najlepšie a premenujte ju na skratku vášho jazyka.

Posledný krok je prejsť všetky súbory okrem **index.js** a preložiť výrazy v úvodzovkách do vášho jazyka.