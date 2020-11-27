Welcome to the grubenlampe wiki!

Entscheidungen

* Es gibt zuerst eine API und ein CLI tool
* WebGUI kann aber muss ja nicht
* Relevante Informationen werden in Grubenlampe DB gespeichert
  * Organisationen und deren Benutzer
  * ASNs zu Organisationen
  * IP assignments der Organisationen
  * Tunnel und deren Transfernetze
* Transfernetz-Blöcke werden in Netbox als Container angelegt
* Automation wird per Salt durchgeführt
* Salt holt Daten von Grubenlampe und stellt den Zustand in der Infrastruktur her
* Zeit löst einen neuen Salt run aus (Wegen Telekom-Erfahrung zwei Mal pro Tag)
* Statische Dinge werden weiter in Netbox gepflegt (Interfaces, Peerings und so)
* Aktualisierung der RIPE-DB wäre sehr nett (Kalle Grubenlampe macht das)
