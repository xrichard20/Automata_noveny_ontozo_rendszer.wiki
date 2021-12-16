`import RPi.GPIO as GPIO` **GPIO könyvtár meghívása**

`import time, datetime` **idő, dátum könyvtárak meghívása**

`from pushbullet import Pushbullet` **PushBullet könyvtár meghívása (Push üzenetek kezelése)**

`GPIO.setwarnings(False)` **Figyelmeztetések kikapcsolása (konzol átláthatósága miatt)**

`pb = Pushbullet("o.MA0CxmOB3mb4DL0Yp7WLHPpDSqp69fLM")` **PushBullet token változójának létrehozása**

`print(pb.devices)` **Csatlakoztatott eszközök megjelenítése**

`Szenzor = 40` **Szenzor változó létrehozása az átláthatóság miatt**

`Pumpa = 11` **Perisztaltikus pumpa változó létrehozása az átláthatóság miatt**

`GPIO.setmode(GPIO.BOARD)` **GPIO tüskék számozás szerinti használata**

`GPIO.setup(Szenzor, GPIO.IN)` **Szenzor beállítása bemenetként**

`GPIO.setup(Pumpa, GPIO.OUT)` **Pumpa beállítása kimenetként**

`while True:` **Végtelen ciklus létrehozása**

`pontos_ido=datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")` **datetime függvény segítségével pontos rendszeridő meghatározása**

`if GPIO.input(Szenzor):` **Ha jelet ad a szenzor**

` GPIO.output(Pumpa, GPIO.LOW)` **Átvált a relay, elindul a pumpa**

`time.sleep(2)` **2 másodperc késleltetés**

`else:` **Ha nem ad jelet a szenzor**

` GPIO.output(Pumpa, GPIO.HIGH)` **Átvált a relay, leáll a pumpa**

`time.sleep(2)` **2 másodperc késleltetés**

`dev=pb.get_device('Xiaomi Mi 9 SE')` **Csatlakoztatott eszköz felismerése**

`push=dev.push_note("Megöntözve ekkor:", pontos_ido)` **Push üzenet küldése az összes csatlakoztatott eszközre**