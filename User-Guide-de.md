# Einschalten
Schließen Sie ein Micro-USB-Stromkabel an den USB-Anschluss oben in der Nähe der kleinen Antenne an.

# Zugangsdaten

## Lokaler Benutzer
**Benutzername** `nomad`<br>
**Password** `nomad` 

## Access Punkt
**SSID** `Meshed-Banana-XXXX`<br>
**Password** `ChangeMe`

## Access Punkt Browser Zugang 
**Username** `admin`<br>
**Password** `secret`

# Zugangsmoeglichkeiten 
## Zum MeshedBanana Access Punkt verbinden
Warten Sie nach dem Einschalten beim ersten Start ca. 5 Minuten, bis sich das System konfiguriert hat. Lassen Sie danach Ihr Smartphone/Ihren Laptop nach WLAN-Netzwerken suchen und verbinden Sie sich mit `Meshed-Banana-XXXX` (XXXX ist eine Zufallszahl). Das Passwort ist `ChangeMe`.
<br>
<br>
![](pictures/usage/MeshedBanana_WiFi.png)
<br>

## RaspAP Browser Zugang 
Sobald die Verbindung hergestellt ist, können Sie ein Browserfenster öffnen und zu `192.168.50.1` navigieren.<br>
Melden Sie sich mit Benutzername `admin` und Passwort `secret` im RaspAP Web Zugang an.<br>
<br>
![](pictures/usage/RaspAP_Dashboard.png)
<br>

## ssh
Sie können sich mit `ssh nomad@192.168.50.1` mit dem Passwort nomad in das System einloggen.

## vnc
Sie koennen sich mit dem Desktop auf dem System unter vnc://192.168.50.1:5900 verbinden, und sich dann dort mit dem `nomad` Benutzer anmelden.<br>
<br>
![](pictures/usage/vnc_login.png)<br>
<br>
![](pictures/usage/vnc_desktop.png)
<br>

# Sicherheit 
Da alle Konten auf dem System vorab erstellt sind und über Standardpasswörter verfügen, wird dringend empfohlen, Ihre Passwörter nach ersten Einschalten zu ändern.

## Lokaler Benutzer 
- Loggen sie sich via ssh ein (Instruktionen oben)
- Aendern Sie das Passwort
  `passwd nomad`

## Access Punkt 
Das Passwort sowie die ssid für den Access Punkt können Sie im RaspAP Brwoserzugang unter `Accesspoint` aendern.
<br>
![](pictures/usage/RaspAP_Hotspot_security.png)
<br>

## RaspAP Browser Zugang
Das Passwort für das Admin-Konto des RaspAP Browserzugangs kann in selbigen unter `Authentication` geändert werden<br>
<br>
![](pictures/usage/RaspAP_Authentication.png)
<br>

# Mit vorhandenem WiFi verbinden
Wenn Sie ein vorhandenes WLAN-Netzwerk in Reichweite haben, können Sie MeshedBanana über die Web-Benutzeroberfläche damit verbinden:
- Melden Sie sich bei `192.168.50.1` an ![](pictures/usage/RaspAP_Dashboard.png)
- Klicken Sie auf `WiFi Client` ![](pictures/usage/RaspAP_WiFi_client.png)
- Wenn Ihre lokalen WLAN-Netzwerke nicht angezeigt werden, klicken Sie auf `rescan`
- Geben Sie Ihr WLAN-Passwort für das Netzwerk ein, mit dem Sie sich verbinden möchten, und klicken Sie auf `Add`
- Klicken Sie auf `Networking`, um die Netzwerkadresse anzuzeigen, die dem System vom WiFi-Netzwerk zugewiesen wurde. ![](pictures/usage/RaspAP_Networking.png)

Über die zugewiesene IP-Adresse können Sie nun auch aus Ihrem lokalen WLAN-Netzwerk auf MeshedBanana zugreifen

# Reticulum
Nach dem Start fungiert MeshedBanana als Reticulum-Propagationsknoten und führt eine Nomadnet-Instanz aus. Sie können es einfach verwenden, um andere Reticulum-Anwendungen, wie z. Sideband auf einem Android-Gerät oder Windows/Linux-Desktop damit zu verbinden.
- Installieren Sie die neueste Sideband-Version auf z.B. einem Android-Gerät und starten Sie es 
- Verbinden Sie es mit dem `Meshed-Banana-XXXX` Access Punkt oder dem selben WLAN-Netzwerk, mit dem Sie MeshedBanana verbunden haben 
- Beobachten Sie die Ankündigungsliste der Sideband-App für einen Propagationsknoten namens `Meshed-Banana-XXXX` 
- Waehlen Sie ihn in der Sideband App als Propagtions Knoten aus

Falls Sie die Ankündigungen nicht sehen, führen Sie nomadnet auf MeshedBanana aus und lösen Sie die Ankündigung von dort aus manuell aus. Siehe Abschnitt nomadnet fuer eine Beschreibung wie es genstartet wird. 

# LoRa
Die LoRa-Konnektivität funktioniert automatisch, sobald andere Reticulum/LoRa-Geräte in Reichweite sind.
Falls Sie die LoRa-Konfiguration für das Retikulum ändern müssen, können Sie ein kleines Tool ausführen
<br>
<br>
![](pictures/usage/vnc_lora_config.png)
- Einloggen per ssh 
  `ssh nomad@192.168.50.1`
- Starten mit 
  `lora_config.sh`

# Neustart/Ausschalten
Um das Gerät auszuschalten oder neu zu starten, können Sie den `System` Bereich im RaspAP Browser Zugang verwenden
<br>
![](pictures/usage/RaspAP_System.png)
<br>

# Lokale Applikationen
## Nomadnet
[Nomadnet](https://github.com/markqvist/nomadnet) Nomadnet ist eine terminalbasierte Chat-Anwendung, die sichere 1:1-Chats über das Reticulum-Netzwerk ermöglicht.<br>
![](pictures/usage/vnc_NomadNet.png)
Sie können es direkt auf Meshed Banana ausführen.

### Via ssh/console
- Einloggen per ssh 
  `ssh nomad@192.168.50.1`
- Starten mit
  `nomadnet`

### Via vnc
- Verbinden ueber vnc
  `vncviewer 192.168.50.1:5900`
- Einloggen am Desktop 
- Doppelklicken Sie auf das NomadNet Icon

## Sideband
**BITTE BEACHTEN SIE – SIDEBAND FUNKTIONIERT DERZEIT NICHT AUF DEM BANANA PI ZERO – DIE URSACHE WIRD MOMENTAN UNTERSUCHT**
[Sideband](https://github.com/markqvist/Sideband) Sideband ist eine Reticulum-1:1-Chat-Anwendung für Android, Linux Desktop oder Windows, die mit Meshed Banana über WLAN verwendet werden kann.<br>
![](pictures/usage/vnc_Sideband.png)

### Via vnc
- Verbinden ueber vnc 
  `vncclient 192.168.50.1:5900`
- Einloggen am Desktop 
- Doppelklicken Sie auf das Sideband Icon 
