# Tabellen in der Datenbank

## controller
In der Tabelle "controller" werden die Controller eingetragen. Wenn du verschiendene Sites hast, muss für jede Site ein eigener Eintrag angelegt werden.

## Felder
* controller_id: Wird automatisch ausgefüllt und enthält die ID des Controllers
* controller_url: Die URL zum UniFi oder UNMS Controller
* controller_user: Ein Benutzer zum Controller mit lesendem Zugriff auf die jeweilige Site
* controller_pass: Das zugehörige Passwort
* controller_site: Die Site-ID der Router auf dem Controller
* controller_vendor_id: Die VendorID des Controllers. Die ID wird zum Feld vendors.vendor_id referenziert

## router
In dieser Tabelle werden die Router eingetragen.

## Felder
* router_id: Wird automatisch ausgefüllt und enthält die ID des Routers
* router_ipv4: (Optional) Enthält die IPv4 des Routers
* router_ipv6: (Optional) Enthält die IPv6 des Routers
* router_mac: Die MAC Adresse des Routers
* router_lat: Koordinaten des Routers, hier der Breitengrad
* router_lon: Koordinaten des Routers, hier der Längengrad
* router_nexthop: Bei UNMS Geräten kann hier die MAC der Gegenstelle eingetragen werden um schöne Linien im Monitoring zu zeichnen
* router_vendor_id: Die VendorID des Routers
* controller_id: Die ID des Controllers. Referenz zu controller.controller_id
* router_fff_contact: Die Email Adresse des Betreibers. Wird für's Monitoring benötigt
* router_fff_hood: Die Hood in der der Router sich befindet.

## vendors
Die Hersteller-Liste

## Felder
* vendor_id: Wird automatisch ausgefüllt und enthält die ID des Herstellers
* vendor_name: Der Name des Herstellers