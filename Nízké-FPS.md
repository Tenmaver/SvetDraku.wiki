# Málo FPS? Pomalé načítáno? Nedostatek paměti? Zvláštní záseky z ničeho nic?

Všechny tyto problémy jsou způsobeny Twitch aplikaci které nebere všechnu nevyužitou systémovou RAM a nedává jí Javě.

Můžete to opravit následovně:

Klikněte pravým na ikonku profilu, a kliknutím na "Zobrazit Profil". Nyní v pravém horním rohu najdeme symbol "⚙️"
a vybereme "Nastavení Profilu". Nyní nám vyběhne tabulka ve které odemkneme systémová nastavení (Odškrtněte pryč "Použít Systémová Nastavení") a posuňte posuvník doprava, aby jste přiřadili více RAM ale jen tolik kolik si můžete dovolit.
Následně klikněte na "OK" a zapněte modpack.

Pokud stále máte potíže, hlavně pokud jste přiřadili více RAM a ta se stále naplňuje a nestačí vám přímo ve hře. (Zmáčkněte F3 - v pravém horním rohu lze vidět využití RAM), tak přidejte tyto java argumenty do stejné lokace které je zmíněná nad tímto textem (Nastavení Profilu) ve své Twitch aplikaci:

> -d64 -XX:+UseG1GC -Dsun.rmi.dgc.server214748.gcInterval=2147483646 -XX:+UnlockExperimentalVMOptions -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M