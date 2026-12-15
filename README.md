# Tunnelers

## Tunnelers Online 1.2.1

Podzemní aréna pro 2 až 8 hráčů včetně botů. Battle Royale se hraje na jediné kolo bez návratu. Na mapě 2000 × 1125 máš 20 sekund na přípravu. Kruh se pak stahuje 90 sekund. Kanón má neomezené střelivo. Energie, miny ani opravy zde nejsou. V bednách najdeš až tři štíty, každý pohltí jeden zásah. Klasika na tři výhry a Deathmatch zůstávají bez zóny. Týmy jsou pro čtyři hráče, místní duel pro dva.

## Telefon

- Na iPhonu otevři hru v Safari, vyber **Sdílet → Přidat na plochu** a ponech zapnuté **Otevřít jako webovou aplikaci**, pokud se tato volba zobrazí. Hru pouštěj z nové ikony. Lišty prohlížeče zmizí.
- Na telefonu s podporou celé obrazovky se hra při startu pokusí skrýt ovládací prvky prohlížeče. Přepnout zobrazení můžeš i tlačítkem vpravo nahoře.
- Vlevo táhni prstem pro pohyb, vpravo podrž prst pro střelbu. Na počítači použij šipky nebo WASD a mezerník.

## Online hra

Všichni otevřete tuto verzi hry. Zakladatel zvolí počet hráčů a pošle ostatním šestimístný kód. Volná místa může doplnit boty.

GitHub Pages hostuje statické soubory. Při online hře zprostředkuje navázání spojení veřejný PeerServer služby PeerJS. Hru simuluje zakladatel, ostatní hráči se připojují přes WebRTC. Hráči si mohou navzájem zpřístupnit síťové adresy. Pokud síť přímé spojení blokuje, zkuste stejnou Wi-Fi. Tato verze nemá vlastní záložní přenosový server. Hra s boty se k párovací službě nepřipojuje.

Součástí je [PeerJS 1.5.5](https://github.com/peers/peerjs) pod [licencí MIT](game/peerjs.LICENSE).

Hudbu v menu spustíš klepnutím na notu. Písmo Jersey 10 je součástí hry pod [licencí SIL OFL](game/fonts/OFL.txt).
