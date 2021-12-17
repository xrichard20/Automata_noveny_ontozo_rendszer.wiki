# Kezdeti nehézségek

**A legnagyobb problémánk az volt, hogy fogalmunk sem volt arról, hogy hogyan kezdjünk bele a projektbe. Semmiféle tapasztalatunk nem volt az elektronikával kapcsolatban. Nem voltunk biztosak abban, hogy milyen eszközökre van szükségünk, és ezeket honnan tudjuk beszerezni.**

# Probléma az SD kártyával

**A projekthez AliExpressen keresztül szereztük be a felhasznált elemek nagy részét. Az onnan származó márkátlan SD kártya egy idő után korruptálódott, teljesen használhatatlanná vált. Emiatt elölről kellett kezdenünk az egészet. Beszereztünk egy normális SD kártyát, amivel gördülékenyen ment a munka.**

# Raspberry Pi kamera modullal kapcsolatos nehézségek

**Eleinte tökéletesen működött a kamera modul, viszont egy idő után néha elindult, néha nem. Megijedtünk, hiszen ha rendeltünk volna egy újat, az valószínűleg nem érkezett volna meg határidőre, ezért több időt fektettünk a probléma megoldásába. Azt gondoltuk, hogy a szoftverrel lesz a probléma, ezért keresnünk kellett több alternatívát, hogy biztosan működjön. Ezáltal két féle képpen is tudjuk streamelni a kamera képét. A RaspController nevű mobil applikációban van egy ilyen funkció, tehát bármi féle kód nélkül láthatjuk a streamet. A második megoldás egy python script, aminek segítségével a kamera streamet böngészőn keresztül tudjuk nézni, csupán a Raspberry Pi IP-címét és utána a 8000-es portot kell írni, és működik is. Feltételezzük, hogy az SD kártya hibája miatt instabillá vált operációs rendszer miatt nem indult el a kamera, hiszen miután beüzemeltük az újat, semmi probléma nem volt vele.**

**A kamera.py fájl a `python3 /home/pi/Desktop/Autostart/kamera.py` paranccsal indítható a terminál segítségével.**

**Forrás: https://randomnerdtutorials.com/video-streaming-with-raspberry-pi-camera/**