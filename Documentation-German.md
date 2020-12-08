# Vorbemerkung

Bitte beachten Sie, dass in der Dokumentation in deutscher Sprache die benannten Magento Standard Bezeichnungen (z.B. Pfadangaben) je nach dem von Ihnen verwendeten deutschen Sprachpaket leicht abweichen können.

Exemplarisch:

```
Stores → Konfiguration → Verkäufe → Versandmethoden
```

```
Stores → Konfiguration → Umsatz → Versandmethoden
```

# GLS Business Shipping für Magento 2

Die Extension GLS Business Shipping für Magento 2 bietet ihnen verschiedene Versandarten im Bestellprozess an. Die anschließende Bestellabwicklung mit GLS-Paketscheindruck kann direkt aus Magento heraus erfolgen. Bitte beachte, GLS Shipping ist ein Plugin für Kunden der **GLS Germany GmbH & Co. OHG**.

## Inhalt

[[_TOC_]]

## Installation

Die Extension GLS Business Shipping für Magento 2 besteht aus ... . Als Integrator erhalten Sie das [Composer-Package](...) `...` vom [Magento Marketplace](https://marketplace.magento.com/gls-shipping-m2.html). Fahren Sie mit der [Installation über den Magento Extension Manager](https://docs.magento.com/marketplace/user_guide/buyers/install-extension.html) fort oder nutzen Sie die [Befehlszeilen-Installationsprozedur](https://devdocs.magento.com/extensions/install/).


## Anforderungen für Produktivbetrieb

Die Extension kommuniziert mit den Webservices der GLS WebAPI. Die Integration kann im Sandbox-Modus getestet werden.

Um die Extension im Produktivbetrieb nutzen zu können, ist ein Vertrag als GLS-Geschäftskunde erforderlich. 

Sie sind noch kein GLS-Geschäftskunde und möchten ein individuelles Angebot erhalten? Nutzen Sie einfach die Option, welche für Sie am bequemsten ist:
* [GLS-Geschäftskunde werden Online Formular](https://www.gls-pakete.de/geschaeftlich-versenden/geschaeftskunde-werden)
* E-Mail an telesales@gls-germany.com
* +49 (0) 6677 / 646 38 6000 (Mo.–Fr. 8:00 – 17:00 Uhr)

Die folgenden Angaben sind zur Konfiguration der Extension erforderlich:
* GLS WebAPI User
* Passwort
* Kunden-ID
* Kontakt-ID

> :exclamation: Screenshot -> ![de__account_settings](uploads/828834a62423715425a8ca765f37e311/de__account_settings.png)

## Szenarien

Im folgenden Abschnitt werden allgemeine Anwendungsfälle für die Versandabwicklung beschrieben. Die einzelnen Kapitel erläutern die Anforderungen und Abläufe.

### Checkout mit GLS Business Shipping

#### Store-Konfiguration

Die Extension unterstützt nur den Versand aus Deutschland. Es ist wichtig, die Store-Konfiguration dementsprechend vorzunehmen:

```
Stores → Konfiguration → Allgemein → Allgemein → Store-Information
```
* Store Name
* Store Kontakt Telefon
```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Ursprung
```
* Land (muss Deutschland sein)
* Region / Bundesland
* Postleitzahl
* Stadt
* Adresse

Beachten Sie, dass alle Adressen gültig sein müssen. Daten wie "Beispielstr. 1234" funktionieren nicht.

#### Konfiguration der Versandkosten

Um GLS Business Shipping für Kunden anbieten zu können, muss mindestens eine Versandmethode konfiguriert und mit der Extension verknüpft sein. Navigieren Sie zum Konfigurieren einer Versandart zum Abschnitt _Versandarten_. Im folgenden Beispiel wird die integrierte Versandmethode _Flat Rate (Festpreis)_ verwendet.

Gehen Sie in die Konfiguration der Versandart _Flat Rate_:

```
Stores → Konfiguration → Verkäufe → Versandarten → Flat Rate (Festpreis)
```

Die Versandkosten richten sich nach Ihrem individuellen Vertrag. Konfigurieren Sie die Kosten je nach Möglichkeit der Versandart. Hier wird der Versandpreis festgelegt, **der dem Kunden berechnet wird**.

Tragen Sie einen Namen ein, der dem Käufer im Checkout angezeigt werden soll. Stellen Sie sicher, dass die Versandart (in diesem Beispiel _Flat Rate_) **nicht aktiviert** ist.

> :exclamation: Screenshot -> ![de__flatrate_settings](uploads/1fb03d3039d62a3fa47deae1dbcf51cf/de__flatrate_settings.png)


> :exclamation: :mag_right: **Aktueller Stand Review**

#### Modulkonfiguration

Navigieren Sie in die Konfiguration der Versandart _GLS Business Shipping_:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Business Shipping
```

Aktivieren Sie im Abschnitt _Allgemeine Einstellungen_ die Versandart mit der Checkbox _GLS als Versandart im Checkout anbieten_. Beachten Sie, dass dies nur die Verfügbarkeit der Versandart im Checkout steuert. Funktionen, die nach der Auftragserteilung erfolgen (z.B. Versandabwicklung, Sendungsverfolgung/Tracking), sind unabhängig von dieser Einstellung verfügbar.

Wählen Sie im Abschnitt _Checkout-Darstellung_ die Offline-Versandart aus, die für die Kostenberechnung verwendet werden soll (in diesem Beispiel _Flat Rate_).

> :exclamation: Screenshot -> ![de__paket_checkout_presentation](uploads/76e77c593daae64fde12fe21e288da6f/de__paket_checkout_presentation.png)

### Nutzung von Nachnahme (Cash on Delivery, CoD)

GLS Business Shipping bietet die Zustellung von Paketsendungen per Nachnahme (Cash on Delivery) an. Der eingezogene Betrag wird auf das im GLS Buisness Customer Portal hinterlegte Standard-Bankkonto überwiesen.

#### Bankkonto einrichten

> :exclamation: Kontext bei GLS ???

Gehen Sie im DHL Geschäftskundenportal in den Abschnitt:

```
Versenden → Administration → Nachnahmeeinstellungen
```

> :exclamation: Screenshot -> ![de__cod_bank_account](uploads/a1b91b7458fc3be478ef501f91534d36/de__cod_bank_account.png)

Um eingehende Zahlungen den Bestellungen zuordnen zu können, kann in der Modulkonfiguration der *Verwendungszweck* (mit Platzhaltern) eingegeben werden. Diese Informationen erscheinen auf dem Kontoauszug.

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Business Shipping → Voreinstellungen für Lieferungen → Verwendungszweck Nachnahmezahlung
```

> :exclamation: Screenshot -> ![de__cod_reason_for_payment](uploads/766e52969ca9e5df525c39a0e96e70b4/de__cod_reason_for_payment.png)

> Beachten Sie, dass der GLS Business Shipping Webservice hier maximal 70 Zeichen akzeptiert. Konfigurieren Sie die Platzhalter so, dass die Gesamtlänge diese Grenze nicht überschreitet. Anderenfalls werden Teile des Verwendungszwecks abgeschnitten.

#### Zahlarten zuweisen

In der Standardkonfiguration von Magento müssen Zahlungsarten eindeutig als Nachnahmezahlungen definiert sein. Wenn der Kunde eine Bestellung mit einer dieser Zahlarten aufgibt, ist auf dem Versandetikett ein Nachnahme-Indikator (:exclamation: **GLS Kontext**) zu sehen, und der Paketbote holt die Zahlung beim Empfänger ab.

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung → Nachnahmezahlungsmethoden
```

Wählen Sie die Zahlart(en) für Nachnahmezahlungen aus.

> :exclamation: Screenshot -> ![de__cod_payment_methods](uploads/fe172374332dd09fa8cb5d04ac8d17af/de__cod_payment_methods.png)

Zahlarten, die hier mit Nachnahme verknüpft wurden, werden im Checkout automatisch ausgeblendet, wenn:
* Nachnahmezahlungen für das Empfängerland nicht verfügbar sind, oder
* Zusatzservices gewählt wurden, die mit Nachnahme nicht kompatibel sind (z.B. Zustellung an Nachbarn)

> Beachten Sie, dass Nachnahmesendungen nicht in mehrere Teilsendungen (Partial Shipments) aufgeteilt werden können.

### Erstellen eines nationalen Versandauftrags

Sofern die [Konfiguration der Extension](#checkout-mit-dhl-paket) vollständig ist, können Bestellungen mit der DHL Versandart angelegt werden.

> :exclamation: Screenshot -> ![de__orders_grid](uploads/6d6d434505dd1b72564ad2cb2d14c819/de__orders_grid.png)

Um ein Versandlabel zu erstellen, muss eine _Sendung_ (Lieferung) im Adminpanel erstellt werden.

Navigieren Sie zur Seite _Neue Sendung_, wählen Sie die zu versendenden Artikel aus und aktivieren Sie die Checkbox _Versandetikett erstellen_ (Create shipping labels).

```
Verkäufe → Bestellungen → Ansehen → Versenden
```

> :exclamation: Screenshot -> ![de__new_shipment](uploads/4c04665c1e2dccd1f3beaa6a5a30508f/de__new_shipment.png)

Wenn Sie auf die Schaltfläche _Lieferschein erstellen…_ (Submit shipment) klicken, wird das Packaging-Popup geöffnet. Hier können die Sendungen einzelnen Paketen zugeordnet und die Parameter angegeben werden.

> :exclamation: Screenshot -> ![de__packaging_popup_domestic](uploads/ad8d97b2774e028c9bfe18a4fb12cf4b/de__packaging_popup_domestic.png)

> Beachten Sie, dass die Zuordnung von Artikeln zu verschiedenen Paketen zu mehreren Versandlabeln ohne Bezug zueinander führt. Sogenannte *Multi-Colli*-Sendungen werden derzeit nicht von GLS Business Shipping unterstützt.

Das DHL Packaging-Popup ist mit Standardwerten aus dem Katalog (Produktattribute) und der Store-Konfiguration vorbelegt. Wenn alles richtig eingestellt ist, ist das Versandetikett nur einen Klick entfernt: Überprüfen Sie die Paket-Einstellungen und klicken Sie auf die Schaltfläche "Versandetikett erstellen".

Für nationale Sendungen sind die wichtigsten Parameter:
* Artikelgewicht
* Versandprodukt
* Verpackungsgewicht (Tara)
* Verpackungsmaße (optional)

Das Artikelgewicht kann (und sollte) im Produktkatalog verwaltet werden:

```
Katalog → Produkte → Bearbeiten → Gewicht
```

Der Standardwert für das Versandprodukt kann in der Modulkonfiguration eingestellt werden:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → Allgemeine Konfiguration → Voreinstellungen für Lieferungen → Versandprodukte
```

Für nationale Sendungen stehen folgende Versandprodukte zur Verfügung:
* Paket National für Sendungen bis 31,5 kg
* Warenpost National (Merchandise Shipment) für kleinere/leichtere Sendungen

Verpackungsgewicht und -abmessungen können in der Modulkonfiguration eingestellt werden:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → Allgemeine Konfiguration → Allgemeine Einstellungen → Meine Pakete
```

> Wenn bereits eine Sendung (Lieferung) ohne Buchung eines DHL-Versandetiketts erstellt wurde, können Sie das DHL Packaging-Popup auch nachträglich über die Seite mit den Sendungsdetails aufrufen:

```
Verkäufe → Lieferungen → Anzeigen → Versand und Tracking Information → Versandetikett erstellen...
Verkäufe → Bestellungen → Anzeigen → Lieferungen → Anzeigen → Versand und Tracking Information → Versandetikett erstellen...
```

### Erstellen eines internationalen Versandauftrags mit Zollpapieren

Die Erstellung einer internationalen Sendung ähnelt einer [nationalen Sendung](#erstellen-eines-nationalen-versandauftrags). Wenn eine Sendung Zollpapiere erfordert, erscheinen im Packaging-Popup zusätzliche Eingabefelder:
* Zollwert
* Tarifnummer (HS Code)
* Ursprungsland
* Exportbeschreibung (pro Artikel)
* Zollwert des Pakets
* Paketbeschreibung
* Handelsklauseln
* Inhaltskategorie
* Beschreibung des Inhalts
* Zusatzentgelte
* Einlieferungsstelle
* Genehmigungs-Nummer
* Bescheinigungs-Nummer
* Elektronische Export-Benachrichtigung (ja / nein)

> :exclamation: Screenshot -> ![de__packaging_popup_customs](uploads/35751feafcc0fdec78a22b3345bfd003/de__packaging_popup_customs.png)

Die zusätzlichen Angaben sind mit den Standardwerten aus Katalog (Produkt-Attribute) und Modulkonfiguration vorbefüllt:

* Zollwert wird berechnet aus Artikelpreisen und Steuerkonfiguration
* Exportbeschreibung, HS-Code und Ursprungsland können im Katalog verwaltet werden
* Paketbeschreibung basiert auf den einzelnen Artikeln
* Die übrigen Parameter können in der Modulkonfiguration eingestellt werden:

```
Katalog → Produkte → Bearbeiten → DHL Artikelbeschreibung
Katalog → Produkte → Bearbeiten → DHL Zolltarifnummer (HS Code)
Katalog → Produkte → Bearbeiten → Herstellungsland
```

```
Stores → Konfiguration → Verkäufe → Versandmethoden → Allgemeine Konfiguration → Voreinstellungen für Lieferungen
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Business Shipping → Voreinstellungen für Lieferungen
```

### Zugriff auf Versandlabel

Auf die Versandlabel-PDFs kann einzeln oder gesammelt für mehrere Lieferungen zugegriffen werden (Massenaktion).

Um das Label für eine einzelne Lieferung zu öffnen, gehen Sie auf die Lieferungs-Detailseite und klicken Sie im Abschnitt _Versand und Tracking-Informationen_ auf _Versandaufkleber drucken_.

```
Verkäufe → Lieferungen → Ansehen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen
```

> :exclamation: Screenshot -> ![de__print_shipping_label](uploads/9ec7521c63670a9b842a7a4bb706ed64/de__print_shipping_label.png)

Zum Öffnen der Versandlabel mehrerer Lieferungen auf einmal:
* gehen Sie in die Liste der Bestellungen oder der Lieferungen,
* wählen Sie die gewünschten Bestellungen oder Lieferungen,
* wählen Sie die Massenaktion _Paketaufkleber drucken_.

```
Verkäufe → Lieferungen
```

> :exclamation: Screenshot -> ![de__shipments_grid_mass_print](uploads/25182eb1bb44f7f79eb42dfd4ade7c00/de__shipments_grid_mass_print.png)

```
Verkäufe → Bestellungen
```

> :exclamation: Screenshot -> ![de__orders_grid_mass_print](uploads/89772127d85d22f2384ddcfa62e4c1ed/de__orders_grid_mass_print.png)

Beachten Sie bitte, dass hiermit nur die Versandlabel geöffnet werden können, die bereits im Shopsystem angelegt sind.

### DHL-Zusatzservices anbieten (für Käufer)

GLS Business Shipping bietet Paketempfängern zusätzliche Services an. Mit der Extension können Händler dem Käufer diese Dienste über die Modulkonfiguration anbieten:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → DHL-Paket → Zusätzliche Versandservices im Checkout → Zusätzliche Dienstleistungen
```

Der Service _Paketankündigung_ überträgt die E-Mail-Adresse des Käufers an DHL, um Benachrichtigungen über den Lieferfortschritt zu ermöglichen. Mit den Services _Ablageort_ und _Nachbarschaftszustellung_ können Käufer einen alternativen Zustellort für ihre Lieferung angeben.

Mit dem Dienst _Liefertag_ können Käufer einen Tag für die Zustellung angeben. Dieser Service ist mit zusätzlichen Kosten verbunden, die zum Bestellbetrag des Käufers hinzugefügt werden können. Wenn zusätzliche Gebühren angegeben werden, werden diese als separate Position in der Bestellung angezeigt.

> :exclamation: Screenshot -> ![de__service_surcharge](uploads/9a5b3710f6ff610696e39f0d10472f68/de__service_surcharge.png)

Zusatzservices sind nur für Käufer im Checkout verfügbar. Sie können nicht bei Admin-Bestellungen gebucht werden. Beim Erstellen des Versandlabels kann die Auswahl des Käufers nur vollständig deaktiviert werden. Es ist nicht möglich, den ausgewählten Wert zu ändern (z.B. einen anderen Liefertag auszuwählen).

### Lieferungen an DHL-Abholorte (für Käufer)

Mit der Extension können Käufer einen Abholort für die Zustellung auswählen. Im Checkout ermöglicht eine interaktive Karte die Suche nach Orten, an die das Paket anstelle der regulären Lieferadresse geliefert werden soll.

> :exclamation: Screenshot -> ![de__parcel_station_search](uploads/acc2492bc3891075256ff46af67c4dff/de__parcel_station_search.png)

Konfigurieren Sie dazu ein [MapBox-API-Token](https://account.mapbox.com/access-tokens) für OpenStreetMap und aktivieren Sie den Dienst in der Modulkonfiguration:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → Allgemeine Konfiguration → Einstellungen für Abholort-Suche → MapBox-API-Token
Stores → Konfiguration → Verkäufe → Versandmethoden → DHL-Paket → Zusätzliche Versandservices im Checkout → Zusätzliche Dienstleistungen → Lieferung an Paketstation anbieten
```

GLS Business Shipping unterstützt zwei Arten von Abholorten für die Erstellung von Versandlabeln: *DHL Packstation* und *DHL Postfiliale*. Der Typ *Paketshop* wird nicht unterstützt und ist daher auf der Karte nicht verfügbar.

Verbraucher müssen eine *Post-Nummer* angeben, wenn *Packstation*-Lieferung ausgewählt ist. Für *Postfiliale*-Lieferungen ist eine E-Mail-Adresse ausreichend.

### Buchen weiterer Services (für Händler)

Neben den Zusatzservices für Käufer (verfügbar im Checkout) ermöglich die DHL-Extension die [Buchung weiterer Services](https://www.dhl.de/de/geschaeftskunden/paket/leistungen-und-services/services/service-loesungen.html) für Händler:

* Adress-Validierung (Leitkodierung)
* Alterssichtprüfung
* Beilege-Retoure
* Zusatzversicherung
* Sperrgut
* Filialrouting

Beim Erstellen eines Versandlabels über das Packaging-Popup können Händler die gewünschten Services wählen:

> :exclamation: Screenshot -> ![de__additional_services](uploads/596cc5548124645dd319921c48d312c1/de__additional_services.png)

Um die wiederholte Service-Auswahl zu vereinfachen können Standardeinstellungen in der Modulkonfiguration gesetzt werden:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Business Shipping → Voreinstellungen für Lieferungen → Nur leitkodierbare Versandaufträge erstellen
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Business Shipping → Voreinstellungen für Lieferungen → Zusätzliche Dienstleistungen
```

### DHL-Zusatzservices in Bestellbestätigungs- und Versandbestätigungsemail

Möchten Sie die vom Kunden in Checkout gewählten Zusatzservices in Bestätigungsemails aufführen, geben Sie Folgendes in Ihren E-Mail Templates an der gewünschten Stelle an:

```
{{layout handle="sales_email_dhl_shipping_services" order_id=$order.entity_id area="frontend"}}
```

### Sendungsverfolgung (Tracking)

Mit der Extension können Käufer und Händler den Versandfortschritt direkt verfolgen. Auf das Tracking-Popup kann über die folgenden Pfade zugegriffen werden:

* Admin-Panel Benutzer:
```
Verkäufe → Bestellungen → Ansehen → Abschnitt Versandinformationen → Bestellung verfolgen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen → Versand und Trackinginformationen → Sendung verfolgen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen → Versand und Trackinginformationen → [Tracking-Nummer]
Verkäufe → Lieferungen → Ansehen → Versand und Trackinginformationen → Diese Sendung verfolgen
Verkäufe → Lieferungen → Ansehen → Versand und Trackinginformationen → [Tracking-Nummer]
```
* Registrierte Benutzer im Shop-Frontend:
```
Mein Konto → Meine Bestellungen → Lieferungen → Alle Sendungen verfolgen
Mein Konto → Meine Bestellungen → Lieferungen → Diese Sendung verfolgen
Mein Konto → Meine Bestellungen → Lieferungen → [Tracking-Nummer]
```
* Gäste im Shop-Frontend:
```
Bestellungen und Retouren → Lieferungen → Alle Sendungen verfolgen
Bestellungen und Retouren → Lieferungen → Diese Sendung verfolgen
Bestellungen und Retouren → Lieferungen → [Tracking-Nummer]
```

Wenn Trackinginformationen verfügbar sind, wird der Ablauf im Popup angezeigt. Andernfalls (z. B. wenn das Versandetikett erstellt, aber noch nicht von GLS Business Shipping gescannt / verarbeitet wurde) wird ein externer Link zum DHL Track & Trace-Portal angezeigt.

### Massenverarbeitung von Sendungen (Mass-Action)

Das manuelle Erstellen von Sendungen kann für Händler mit einem hohen Sendungsvolumen zeitaufwändig sein. Um dieses Problem zu lösen, ermöglicht die Extension die Massenverarbeitung von Sendungen, entweder manuell oder vollautomatisch.

Für beide Varianten müssen Produktattribute und Standardeinstellungen in der Modulkonfiguration (zusätzliche Services, Zolleinstellungen usw.) korrekt festgelegt worden sein. Sendungen, die eine Händlerinteraktion erfordern (z.B. weil das Artikelgewicht nicht im Katalog konfiguriert ist), können nicht über die Massenverarbeitung verarbeitet werden.

Um mehrere bestimmte Bestellungen manuell zu verarbeiten, navigieren Sie zur Bestellliste, wählen Sie die zu verarbeitenden Bestellungen aus und verwenden Sie die Massenaktion _Sendungen erstellen_:

> :exclamation: Screenshot -> ![de__orders_grid_mass_create](uploads/931633dba6f0e69fa47405257a0fcb72/de__orders_grid_mass_create.png)

Um alle wartenden Bestellungen automatisch zu verarbeiten
* [richten Sie Cronjobs ein](https://devdocs.magento.com/guides/v2.3/config-guide/cli/config-cli-subcommands-cron.html#create-or-remove-the-magento-crontab) und
* konfigurieren Sie die automatische Label-Erstellung unter
  ```
  Stores → Konfiguration → Verkäufe → Versandmethoden → Allgemeine Konfiguration → Einstellungen für automatische Sendungserstellung
  ```

Wenn Sie Cronjobs für die vollautomatische Verarbeitung verwenden, wird dringend empfohlen, den Versandstatus im Auge zu behalten, um eine Anhäufung fehlgeschlagener Sendungen zu vermeiden.

### Stornieren von Sendungen

Alle über den GLS Business Shipping-Webservice erstellten Label sind nach ihrer Manifestation kostenpflichtig - unabhängig davon, ob sie tatsächlich verwendet werden oder nicht. Die Sendungsmanifestation erfolgt automatisch jeden Tag im DHL Geschäftskundenportal.

Solange Versandaufträge nicht manifestiert sind, können sie kostenlos storniert werden. Um die Label einer Sendung zu stornieren, rufen Sie die Seite mit den Versanddetails auf und klicken Sie in der Symbolleiste der Hauptaktionen auf die Schaltfläche *Versandaufträge stornieren*:

```
Verkäufe → Lieferungen → Ansehen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen
```

Wenn die Stornierung der Trackingnummern über Webservice nicht fehlgeschlagen ist, werden alle für diese Sendung erstellten DHL-Label storniert und entfernt. Es ist nicht möglich, einzelne Label einer Lieferung mit mehreren Paketen zu stornieren, da Magento es nicht erlaubt, sie einzeln neu zu erstellen.

Beachten Sie, dass in seltenen Fällen einer teilweisen Stornierung (d.h. einige der Trackingnummern konnten storniert werden, andere jedoch nicht) die Label dennoch aus dem System gelöscht werden.

### Überblick über den Label-Status von Bestellungen
Der Magento-Bestellstatus gibt nicht an, ob für eine Bestellung ein *Versandlabel* erstellt wurde oder nicht. Dafür fügt die Extension der Bestellliste eine separate Spalte *DHL Label Status* hinzu. Die möglichen Einträge sind:

* *Ausstehend*: Versandlabel wurden storniert oder noch nicht erstellt.
* *Teilweise*: Versandlabel wurden für einige der bestellten Artikel erstellt.
* *Verarbeitet*: Versandlabel wurden für alle bestellten Artikel erstellt.
* *Fehlgeschlagen*: Versandlabel-Erstellung wurde versucht, ist aber fehlgeschlagen.

Damit der Label-Status in der Tabelle angezeigt wird, muss die Spalte in den Einstellungen aktiviert werden:

> :exclamation: Screenshot -> ![de_orders_grid_label_status_column](uploads/84508397ae264cdfeefd2e8f9f4a0f75/de_orders_grid_label_status_column.png)

Um nach bestimmten Zuständen zu suchen kann die Filterfunktion genutzt werden:

> :exclamation: Screenshot -> ![de__orders_grid_label_status_filter](uploads/7707112e2f4980fdbf01522e683422fb/de__orders_grid_label_status_filter.png)

> Beachten Sie, dass evtl. zwei Spalten mit DHL Label Status zu sehen sind, wenn zusätzlich noch [DHL Versenden für Magento 2 (Vorgängermodul)](https://github.com/netresearch/dhl-module-shipping-m2) installiert ist.

### Export von Versandinformationen

Die Extension sammelt verschiedene Daten für die Versanderfüllung, die nicht Teil des Standard-Magento-Datenschemas sind:

* Paket-Parameter: Paket-Voreinstellungen, Zollinformationen
* Artikel-Parameter: zusätzliche Produktattribute, Zollinformationen
* Service-Parameter: DHL Zusatzservices incl. Mehrkosten

Diese Daten werden von verschiedenen Quellen während des Bestell- und Verarbeitungsprozesses gesammelt:

* Nutzereingaben Checkout
* Katalogdaten
* Eingaben im Admin-Panel
* Modulkonfiguration

Damit Dritt-Systeme in der Lage sind, Lieferungen zu verarbeiten, erweitert die Extension das Schema von Magento-Bestellungen.

Über einen REST API Aufruf von `{{baseUrl}}/V1/orders/:id` können die notwendigen Zusatzinformationen zur Versandverarbeitung aus folgenden Feldern gelesen werden:

* `extension_attributes.shipping_assignments.shipping.`
    * `address.extension_attributes.`
        * `dhlgw_street_name`: Straßenname (ohne Hausnummer)
        * `dhlgw_street_number`: Hausnummer
        * `dhlgw_street_supplement`: Zusatzangaben zur Straßenadresse
    * `total.extension_attributes.`
        * `dhlgw_additional_fee`: Netto-Serviceaufschlag in Währung des Shops
        * `dhlgw_additional_fee_incl_tax`: Brutto-Serviceaufschlag in Währung des Shops
        * `base_dhlgw_additional_fee`: Netto-Serviceaufschlag in Basiswährung
        * `base_dhlgw_additional_fee_incl_tax`: Brutto-Serviceaufschlag in Basiswährung
    * `extension_attributes.`
        * `dhlgw_shipping_options.package`: Paket-Parameter, z.B. Gewicht, Maße, DHL-Versandprodukt
        * `dhlgw_shipping_options.services`: Weitere Services, z.B. Nachnahme, Zusatzversicherung
* `extension_attributes.shipping_assignments.items[].`
    * `extension_attributes.`
        * `dhlgw_country_of_manufacture`: Herstellungsland des Artikels
        * `dhlgw_dg_category`: Gefahrgut-Kategorie des Artikels
        * `dhlgw_tariff_number`: Zolltarifnummer (HS-Code) des Artikels
        * `dhlgw_export_description`: Zollbeschreibung des Artikels
* `extension_attributes.item_applied_taxes[type=dhlgw_fee].applied_taxes[].`
    * `percent`: Steuer-Prozentsatz auf Serviceaufschlag
    * `amount`: Steuerbetrag für Serviceaufschlag in Währung des Shops
    * `base_amount`: Steuerbetrag für Serviceaufschlag in Basiswährung

### Nutzung von Retouren

Mit der Extension können Retourenlabel entweder zusammen mit dem regulären Versandetikett oder nachträglich auf Anfrage erstellt werden.

> Um die Retourenfunktion nutzen zu können, muss der DHL Geschäftskundenvertrag die Funktion *Retouren* sowie eine Abrechnungsnummer für das Produkt *Retoure* enthalten.

#### Beilegeretoure (für Händler)

Ein Retourenlabel kann durch den Händler zusammen mit dem regulären Versandlabel angefordert werden. Dies kann pro Sendung im Packaging-Popup oder standardmäßig über die Modulkonfiguration erreicht werden.

Um ein Retourenlabel für eine einzelne Sendung zu buchen, wählen Sie im Packaging-Popup den Service _Beilegeretoure_.

> :exclamation: Screenshot -> ![de__enclosed_return_label_service_selection](uploads/a43089eb91b6da77c18e90c377a1ec90/de__enclosed_return_label_service_selection.png)

Um standardmäßig ein Retourenlabel bei der Massenverarbeitung von Sendungen zu erstellen, aktivieren Sie _Beilegeretoure_ in der Modulkonfiguration.

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Business Shipping → Voreinstellungen für Lieferungen → Zusätzliche Dienstleistungen → Beilegeretoure
```

> :exclamation: Screenshot -> ![de__enclosed_return_label_default_setting](uploads/3dfb67b7d351319fca3deefedbab3489/de__enclosed_return_label_default_setting.png)

Das Retourenlabel erscheint als weitere Seite im Label-PDF und kann dann [gedruckt](#zugriff-auf-versandlabel) und beim Versand ins Paket gelegt werden.

#### Online-Retoure (für Händler und Käufer)

Ein Retourenlabel kann nachträglich von Händlern oder Käufern erstellt werden, nachdem eine Sendung bereits erstellt wurde. Diese Option lässt sich in die native RMA-Funktion von Magento Commerce (ehemals Enterprise Edition) integrieren, ist aber auch in Magento Open Source (ehemals Community Edition) verfügbar. Der Unterschied zwischen beiden Plattformen besteht darin, dass Magento Commerce die vorige Autorisierung einer Retoure ermöglicht, während der Käufer bei Magento Open Source jederzeit ohne vorherige Genehmigung ein Retourenlabel erstellen kann. Mit der Extension kann ein On-Demand-Retourenlabel erstellt werden, unabhängig davon, welcher Spediteur das Paket geliefert hat.

Für beide Plattform-Editionen muss die Funktion *GLS Business Shipping Retoure* aktiviert werden und die Logindaten müssen konfiguriert sein:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Business Shipping
```

In Magento Open Source können Retourenlabel in der Bestellansicht im Kundenkonto erstellt werden.

```
Mein Konto → Meine Bestellungen → Bestellung ansehen → Retourenlabel erstellen
Bestellungen und Retouren → Bestelldaten absenden → Retourenlabel erstellen (Gast)
```

> :exclamation: Screenshot -> ![de__ondemand_return_button_guest](uploads/8b1bf38833fba5c3c9ea874105b57763/de__ondemand_return_button_guest.png)

Es erscheint ein Formular, in dem Sie die Absenderadresse überprüfen und die Artikel auswählen können, die retourniert werden sollen. Beim Absenden des Formulars wird eine neue Seite mit dem Retourenlabel-PDF und (bei Versand im Inland) einem QR-Code-Bild geöffnet. Das QR-Code-Bild kann verwendet werden, um das Retourenlabel bei der Übergabe der Retoure von einem Paketboten oder einer Abgabestelle (z. B. einer Postfiliale) drucken zu lassen.

> :exclamation: Screenshot -> ![en__ondemand_return_labels](uploads/6286aaf2646090ba427021ccafc8b74d/en__ondemand_return_labels.png)

Der gleiche Ablauf steht Kunden in Magento Commerce zur Verfügung, wenn die native RMA-Funktion für das Store-Frontend deaktiviert ist.

```
Stores → Konfiguration → Verkäufe → Verkäufe → RMA Einstellungen → RMA in Storefront aktivieren: Nein
```

Wenn der native RMA-Prozess hingegen aktiviert ist, muss der Käufer die Retoure zunächst anfragen, welche dann vom Händler genehmigt oder abgelehnt werden kann. Lesen Sie die dazu die [Magento Commerce RMA user documentation](https://docs.magento.com/m2/ee/user_guide/sales/returns.html).


## Datenschutz

Die DHL Shipping-Erweiterung sendet Kundendaten zur Ausführung des Versands an die DHL-Webservices:

* Um verfügbare Zusatzservices im Checkout zu ermitteln, wird die **Postleitzahl** des Käufers an die DHL Parcel Management API gesendet.
* Um ein Versandlabel zu erstellen, wird die **Empfängeradresse** des Käufers an die DHL Business Customer Shipping API gesendet.
* Wenn der Dienst *Paketankündigung* ausgewählt wurde, wird die **E-Mail-Adresse** des Käufers an die DHL Business Customer Shipping API gesendet, um den Käufer über den Paketzustellungs-Fortschritt zu informieren.
* Wenn der Service *Zustellung an Abholort* (Packstation oder Postfiliale) ausgewählt wurde, wird die **Postnummer des Käufers** an die DHL Business Customer Shipping API gesendet, um den Käufer über die Paketzustellung zu informieren.
* Wenn die Zustellung an eine *Postfiliale* ausgewählt wurde und keine Postnummer angegeben wurde, wird die **E-Mail-Adresse** des Käufers an die DHL Business Customer Shipping API gesendet, um den Käufer über die Paketzustellung zu informieren.
* Wenn der Service *Nachbarschaftszustellung* ausgewählt wurde, wird die **Adresse des Nachbarn** an die DHL Business Customer Shipping API gesendet, damit der Paketbote das Paket dorthin liefert.
* Um ein Retourenlabel zu buchen, wird die **Empfängeradresse** des Käufers an die DHL Retouren API gesendet.

Zusätzlich zum Standard Magento Datenbank-Schema speichert die Extension folgende Kundendaten in den genannten Datenbank-Tabellen:

* `dhlgw_recipient_street`: Das `sales_order_address.street` Feld, aufgeteilt in Straßenname, Hausnummer, Adresszusatz
* `dhlgw_quote_address_shipping_option_selection` und `dhlgw_order_address_shipping_option_selection`: Details zu Zusatzservices, die im Checkout gewählt wurden, z.B.
    * die Postnummer des Käufers bei Lieferung an einen Abholort
    * die Adresse des Nachbarn bei Nutzung der Nachbarschaftszustellung

Wenn die Protokollierung (Logging) aktiviert wurde, können die DHL-Logdateien im Magento-Logverzeichnis ebenfalls die oben genannten Daten enthalten. Die Protokollierung sollte nur zur Fehlerbehebung aktiviert sein, und die Log sollten regelmäßig gelöscht werden.

## Fehlerbehebung

Die Spalte *DHL Label Status* in der Bestellliste zeigt an, wenn eine Labelerstellung fehlgeschlagen ist. In diesem Abschnitt werden verschiedene Möglichkeiten zum Aufspüren und Beheben von Fehlerursachen beschrieben. Falls Sie Fragen haben, die in diesem Abschnitt nicht beantwortet wurden, schauen Sie bitte in das [Support Portal (FAQ)](http://dhl.support.netresearch.de/).

### Webservice-Antworten prüfen

Fehlermeldungen vom GLS WebAPI Webservice werden zu den Bestellkommentaren hinzugefügt.

> :exclamation: Screenshot -> ![de__error_message_comments_history](uploads/66c31b5d7aada044c9c4cfbce53b3837/de__error_message_comments_history.png)

Die Genauigkeit der Fehlermeldungen hängt von der Art des Fehlers ab. Wenn nur eine allgemeine Fehlermeldung erscheint, kann die genaue Fehlerursache ermittelt werden, indem die Bestellung einzeln (von Hand) verarbeitet wird:

* Wenn Sie eine Bestellung manuell über das Packaging-Popup versenden, wird die Fehlermeldung des Webservices sofort angezeigt.

  > :exclamation: Screenshot -> ![de__error_message_packaging_popup](uploads/af721e668f9f08f3c4910b28290851ee/de__error_message_packaging_popup.png)

* Beim Nutzung der Massenaktion *Sendungen erstellen* werden die Fehlerursachen für die jeweilige Bestellung über der Auftragsliste angezeigt.

  > :exclamation: Screenshot -> ![de__error_message_orders_grid](uploads/35abbca43771acd173478790af4c2a8e/de__error_message_orders_grid.png)


### Log-Dateien prüfen

Die DHL Shipping-Erweiterung kann so konfiguriert werden, dass die Webservice-Kommunikation protokolliert wird. Navigieren Sie zur Modulkonfiguration und aktivieren Sie die Protokollierung (Logging).

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Business Shipping → Allgemeine Einstellungen → Protokollierung
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Business Shipping → Allgemeine Einstellungen → Protokollierungsstufe
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Business Shipping Returns → Allgemeine Einstellungen → Protokollierung
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Business Shipping Returns → Allgemeine Einstellungen → Protokollierungsstufe
```

Die *Protokollierungsstufe* filtert die Meldungen je nach Schweregrad:

* Fehler: Requests, bei denen die Label-Erstellung fehlgeschlagen ist
* Warnungen: *Fehler* + Requests mit erfolgreicher Label-Erstellungen, bei denen aber Probleme aufgetreten sind, die vom Webservice gelöst wurden
* Info: *Fehler* + *Warnungen* + erfolgreiche Label-Erstellungen ohne Probleme

Die Log-Dateien liegen im Magento Log-Verzeichnis:
* `var/log/dhl_paket.log`
* `var/log/dhl_paket_returns.log`

### Fehler beheben

Sobald die Fehlerursache bekannt ist, können die Daten korrigiert werden, um ein Label zu erstellen. Die relevanten Daten für die Erstellung von Labels sind:

* Modulkonfiguration
* Adressen (Absender und Empfänger)
* Versandoptionen

Stellen Sie in der **Modulkonfiguration** sicher, dass die DHL Geschäftskundendaten (Benutzer, Kennwort, EKP) korrekt konfiguriert sind. Die Teilnahmenummern müssen entsprechend den Vertragsdaten im DHL Konto eingetragen werden. Die Abrechnungsnummer besteht aus *EKP*, *Verfahren* und *Teilnahmenummer*. Beispiel:

| Abrechnungsnummer | EKP        | Verfahren    | Teilnahmenummer |
|-------------------|------------|--------------|-----------------|
| 22222222220101    | 2222222222 | 01 (V01PAK)  | 01              |
| 22222222225302    | 2222222222 | 53 (V53WPAK) | 02              |
| 22222222220703    | 2222222222 | 07 (V07PAK)  | 03              |

Die **Empfängeradresse** des Käufers kann im Abschnitt *Adressinformationen* der Bestellung bearbeitet werden. Durch Bearbeiten der Adresse wird ein Mechanismus ausgelöst, mit dem die Straßenadresse in separate Felder für Straßenname, Hausnummer und Adresszusatz aufgeteilt wird. Wenn dieser Mechanismus fehlschlägt oder nicht zum gewünschten Ergebnis führt, kann die geteilte Adresse manuell nachbearbeitet werden.

> :exclamation: Screenshot -> ![de__address_edit](uploads/0f114519790decccf88065410ba0a9b9/de__address_edit.png)

Die Option _Nur leitkodierbare Versandaufträge erteilen_ (Print Only If Codeable) steuert, ob ein Versandetikett gebucht werden soll, obwohl Adressvalidierungsfehler auftreten. Wenn diese Option aktiviert ist, verhindert ein Validierungsfehler, dass das Etikett erstellt wird. Ist die Option deaktiviert, versucht der DHL-Webservice, kleinere Fehler in der Adresse zu korrigieren, sofern möglich.

**Versandoptionen** (z.B. falsches Gewicht oder ungültige Serviceauswahl bzw. -kombination) können korrigiert werden, indem eine Bestellung manuell über das Packaging-Popup verarbeitet wird.


## Deinstallation

Ausführliche Anweisungen zur Deinstallation des Moduls finden Sie in der Datei `README.md`. 

## Technischer Support

Wenn Sie Fragen haben oder auf Probleme stoßen, werfen Sie bitte zuerst einen Blick in das Support-Portal (FAQ): https://gls.support.netresearch.de

Sollte sich das Problem damit nicht beheben lassen, können Sie das Support-Team über das o.g. Portal oder per Mail unter <gls.support@netresearch.de> kontaktieren.
