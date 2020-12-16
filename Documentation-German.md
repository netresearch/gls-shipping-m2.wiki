![gls_title_image](uploads/c0d42ee510fad245789d8db9b33a8c3a/gls_title_image.png)
# GLS Shipping (Official) für Magento 2

Anbieter des Plugins: **GLS Germany GmbH & Co. OHG**

## Inhalt

[[_TOC_]]


## Gegenstand des Plugins

Die Extension GLS Shipping (Official) für Magento 2 ermöglicht es Ihnen, GLS als Versandart zusammen mit zubuchbaren Services im Checkout anzubieten. Die anschließende Bestellabwicklung mit GLS-Paketscheindruck erfolgt direkt aus dem Magento-Händlerbereich. Die Extension integriert dazu die GLS WebAPI für die Paketverarbeitung und -stornierung in die Auftragsverarbeitung von Magento.

Bitte beachten Sie, dass GLS Shipping ein Plugin für Kunden der **GLS Germany GmbH & Co. OHG** mit Versandursprung in Deutschland ist.

## Vorbemerkung

In der Dokumentation verwendete Bezeichnungen in deutscher Sprache (bspw. Pfadangaben) können je nach verwendetem Sprachpaket leicht abweichen. Beispiel:

```
Stores → Konfiguration → Verkäufe → Versandmethoden
Stores → Konfiguration → Umsatz → Versandmethoden
```

## Installation

Die Extension GLS Shipping (Official) für Magento 2 besteht aus mehreren Paketen. Als Integrator erhalten Sie das Composer-Package `gls/shipping-m2` vom [Magento Marketplace](https://marketplace.magento.com/gls-shipping-m2.html). Weitere benötigte Pakete werden als Abhängigkeiten mit installiert. Fahren Sie mit der [Installation über den Magento Extension Manager](https://docs.magento.com/marketplace/user_guide/buyers/install-extension.html) fort oder nutzen Sie die [Befehlszeilen-Installationsprozedur](https://devdocs.magento.com/extensions/install/).

Die Schritte zur Installation finden Sie auch in der Datei `README.md` des Moduls.

## Anforderungen für den Betrieb

Die Extension kommuniziert mit der GLS WebAPI. Sowohl für das Testen der Integration im Sandbox-Modus als auch für den Produktivbetrieb ist ein Vertrag als GLS-Geschäftskunde erforderlich. 

Sie sind noch kein GLS-Geschäftskunde und möchten ein individuelles Angebot erhalten? Nutzen Sie einfach die Option, welche für Sie am bequemsten ist:
* [Online Formular](https://www.gls-pakete.de/geschaeftlich-versenden/geschaeftskunde-werden)
* E-Mail an telesales@gls-germany.com
* +49 (0) 6677 / 646 38 6000 (Mo.–Fr. 8:00 – 17:00 Uhr)

Die folgenden Angaben sind zur Anbindung der GLS WebAPI erforderlich:
* **GLS WebAPI User**
* **Passwort**
* **Kunden-ID**
* **Kontakt-ID**

![gls_account_settings](uploads/2656f661756983497b2de58ba96830a8/gls_account_settings.png)

## Szenarien

Im folgenden Abschnitt werden allgemeine Anwendungsfälle für die Versandabwicklung beschrieben. Die einzelnen Kapitel erläutern die Anforderungen und Abläufe.

### Checkout mit GLS Shipping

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

Die Extension GLS Shipping beinhaltet keine eigene Versandkostenkonfiguration. Stattdessen kann eine beliebige installierte Versandmethode nach Ihren individuellen Anforderungen konfiguriert und mit GLS verknüpft werden. Navigieren Sie dazu zum Abschnitt _Versandarten_. Im folgenden Beispiel wird die integrierte Versandmethode _Flat Rate (Festpreis)_ verwendet.

Gehen Sie in die Konfiguration der Versandart _Flat Rate_ / _Einheitspreis_:

```
Stores → Konfiguration → Verkäufe → Versandarten → Flat Rate (Einheitspreis)
```

Konfigurieren Sie die Kosten je nach Möglichkeit der Versandart. Hier wird der Versandpreis festgelegt, der dem Kunden berechnet werden wird. Stellen Sie sicher, dass die für GLS zu verwendende Versandart (in diesem Beispiel _Flat Rate_ / _Einheitspreis_) **nicht aktiviert** ist. _GLS Shipping_ bedient sich der hier definierten Werte auch im deaktivierten Zustand. Andernfalls bieten Sie diese Versandmethode im Checkout zusätzlich parallel als eigenständige Methode (dann ohne GLS Verknüpfung) an.

![gls_flatrate_settings](uploads/c18c86606c218d42268bbe3fd33a8ae0/gls_flatrate_settings.png)

Die Vorbereitung anderer Versandmethoden für die Verwendung mit GLS Shipping ist gleichermaßen vorzunehmen. Es kann nur eine Versandmethode mit GLS Shipping verknüpft werden.

#### Modulkonfiguration

Navigieren Sie in die Konfiguration der Versandart _GLS Shipping_:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping
```

Aktivieren Sie im Abschnitt _Allgemeine Einstellungen_ die Versandart mit der Checkbox _GLS als Versandart im Checkout anbieten_. Beachten Sie, dass dies nur die Verfügbarkeit der Versandart im Checkout steuert. Funktionen, die nach der Auftragserteilung erfolgen (z.B. Versandabwicklung, Sendungsverfolgung/Tracking), sind unabhängig von dieser Einstellung verfügbar.

![gls_general_settings_activation](uploads/c29f1d63985e1f3cf307ec13bd59a9c1/gls_general_settings_activation.png)

Wählen Sie im Abschnitt _Checkout-Darstellung_ die Offline-Versandart aus, die für die Kostenberechnung vorbereitet worden ist (in diesem Beispiel _Flatrate_).

![gls_checkout_display](uploads/cd867b1bf3e3f38da9414dff47c30968/gls_checkout_display.png)

In diesem Bereich können Sie bei Bedarf auch den Titel der Versandart ändern, der dem Käufer im Checkout angezeigt wird.

### Nutzung von Nachnahme (Cash on Delivery, CoD)

GLS bietet die Zustellung von Paketsendungen per Nachnahme (Cash on Delivery) an. 

Der eingezogene Betrag wird auf das im GLS Business Customer Portal hinterlegte Standard-Bankkonto überwiesen. Bitte wenden Sie sich an Ihren zuständigen GLS-Kontakt, um Ergänzungen oder Änderungen hinsichtlich der hinterlegten Bankdaten zu bewirken.

#### Nachnahmezahlungen konfigurieren

Installierte Zahlarten müssen für die Verwendung mit GLS Shipping eindeutig als Nachnahmezahlarten gekennzeichnet sein. Wenn der Kunde eine Bestellung mit einer dieser Zahlarten aufgibt, dann ist auf dem Versandetikett ein Nachnahme-Indikator zu sehen, und der Paketbote holt die Zahlung beim Empfänger ab.

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung
```

![gls_cod_settings](uploads/66c2cde7ffa94ba44523c891d631ae6b/gls_cod_settings.png)

Wählen Sie im Feld _Nachnahmezahlungsmethoden_ diejenigen Zahlarten aus, für die bei Erstellung des Paketscheins der Nachnahme-Service gebucht werden soll. Im Feld _Verwendungszweck Nachnahmezahlung_ können Sie einen Text für den Verwendungszweck festlegen, der bei Buchung des Nachnahmebetrags auf Ihr Konto angegeben werden soll. Die Platzhalter werden dabei durch konkrete Werte entsprechend der jeweiligen Bestellung ersetzt.

Beachten Sie, dass Zahlarten, die als Nachnahme gekennzeichnet sind, im Checkout automatisch ausgeblendet werden, wenn:
* Nachnahmezahlungen für das Empfängerland nicht verfügbar sind oder
* Zusatzservices gewählt wurden, die mit Nachnahme nicht kompatibel sind (z.B. Zustellung an Ablageort)

> Beachten Sie, dass Nachnahmesendungen nicht in mehrere Teilsendungen (Partial Shipments) aufgeteilt werden können.

### Erstellen eines nationalen Versandauftrags

Sofern die [Konfiguration der Extension](#checkout-mit-gls-shipping) vollständig ist, können Bestellungen mit der Versandart GLS Shipping angelegt werden.

> :exclamation: Screenshot -> ![de__orders_grid](uploads/6d6d434505dd1b72564ad2cb2d14c819/de__orders_grid.png)

Für diese Bestellungen erstellen Sie den Paketschein, indem Sie im Administrationsbereich die Bestellung öffnen und anschließend zur Seite _Neue Sendung_ navigieren. Wählen Sie dort die zu versendenden Artikel aus und aktivieren Sie die Checkbox _Versandetikett erstellen_.

```
Verkäufe → Bestellungen → Ansehen → Versenden
```

Wenn Sie auf die Schaltfläche _Lieferschein erstellen…_ / _Versand übermitteln…_ klicken, wird das Packaging-Popup geöffnet. Dort können die für die Sendung ausgewählten Artikel einzelnen Paketen zugeordnet und weitere Sendungsoptionen festgelegt werden.

![gls_packaging_popup_clicktoopen](uploads/7ce351c6dbc7103a2e1ca4c7d3d912cc/gls_packaging_popup_clicktoopen.png)

> Beachten Sie, dass die Zuordnung von Artikeln zu verschiedenen Paketen zu mehreren Paketscheinen ohne Bezug zueinander führt. Sogenannte *Multi-Colli*-Sendungen werden derzeit nicht von GLS Shipping unterstützt.

Das Packaging-Popup ist mit Standardwerten aus dem Katalog (Produktattribute, z.B. Gewicht) und der Store-Konfiguration (z.B. Gewichtseinheit) vorbelegt. Wenn alles richtig eingestellt ist, ist der Paketschein nur einen Klick entfernt: Überprüfen Sie die Paket-Einstellungen und klicken Sie auf die Schaltfläche "Versandetikett erstellen".

![gls_packaging_popup](uploads/aa9a50fa28d9406d5c5c5b8c66e07cc1/gls_packaging_popup.png)

Für nationale Sendungen sind die wichtigsten Parameter:
* Artikelgewicht
* Verpackungsgewicht (Tara)

Um diese Angaben nicht für jeden Paketschein im Packaging-Popup erneut ausfüllen zu müssen, sollten die Artikelgewichte im Produktkatalog und das Verpackungsgewicht in der Modulkonfiguration festgelegt werden:

```
Katalog → Produkte → Bearbeiten → Gewicht
```

![gls_product_weight](uploads/57668af98894a2b7a59651ca91fca1d6/gls_product_weight.png)

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung → Pakete
```

> :exclamation: Screenshot ergänzen

Wenn bereits eine Sendung (Lieferung) ohne Buchung eines Paketscheins erstellt wurde, können Sie das Packaging-Popup auch nachträglich aufrufen:

```
Verkäufe → Lieferungen → Anzeigen → Versand und Tracking Information → Versandetikett erstellen...
Verkäufe → Bestellungen → Anzeigen → Lieferungen → Anzeigen → Versand und Tracking Information → Versandetikett erstellen...
```

### Erstellen eines internationalen Versandauftrags

Die Erstellung einer internationalen Sendung ähnelt einer [nationalen Sendung](#erstellen-eines-nationalen-versandauftrags). Zusätzlich erscheint im Packaging-Popup das Eingabefeld _Incoterm_. Für dieses Feld kann über die Modulkonfiguration ein Vorgabewert festgelegt werden:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Standardeinstellungen für die Paketscheinerstellung → Frankatur
```

### Zugriff auf Versandlabel

Auf die Versandlabel-PDFs kann einzeln oder gesammelt für mehrere Lieferungen zugegriffen werden (Massenaktion).

Um das Label für eine einzelne Lieferung zu öffnen, gehen Sie auf die Lieferungs-Detailseite und klicken Sie im Abschnitt _Versand- und Tracking-Informationen_ auf _Versandetikett drucken_.

```
Verkäufe → Lieferungen → Ansehen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen
```

![gls_print_label](uploads/56a31abcbe31c9c455d6370a51cc8d8e/gls_print_label.png)

![gls_national_label](uploads/fb12399b642bd2281a3ac224bc846095/gls_national_label.png)

Zum Öffnen der Versandlabel mehrerer Lieferungen auf einmal:
* gehen Sie in die Liste der Bestellungen oder der Lieferungen,
* wählen Sie die gewünschten Bestellungen oder Lieferungen,
* wählen Sie die _Massenverarbeitung -> Versandetiketten drucken_.

```
Verkäufe → Lieferungen
```

![gls_shipments_grid_mass_print](uploads/8ec0bb6fce96f3cf3540f68d3795b289/gls_shipments_grid_mass_print.png)

```
Verkäufe → Bestellungen
```

> :exclamation: **Screenshot GLS Kotext**->

Beachten Sie bitte, dass hiermit nur die Versandlabel geöffnet werden können, die bereits im Shopsystem von der GLS WebAPI abgerufen worden sind.

### Zubuchbare Services für Paketempfänger

GLS Shipping bietet Paketempfängern zubuchbare Services an. Mit der Extension können Händler dem Käufer diese Dienste über die Modulkonfiguration anbieten:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Versandoptionen für Käufer im Checkout
```

![gls_checkout_services](uploads/173ba74aa52ba77dee592932d289e83e/gls_checkout_services.png)

* Der Service _FlexDeliveryService_ überträgt die E-Mail-Adresse des Käufers an GLS. GLS informiert Ihre Empfänger über die voraussichtliche Zustellung und stellt eine Vielzahl an Zustelloptionen zur Verfügung.
* Mit _DepositService_ können Käufer einen alternativen Ablageort für ihre Lieferung angeben. GLS stellt das Paket am vom Empfänger gewünschten Ort ab.
* Mit _Guaranteed24Service_ können Käufer die garantierte Zustellung am nächsten Werktag (außer samstags) – deutschlandweit ordern.

Zubuchbare Services können sich auf die tatsächlich anfallenden Versandkosten auswirken. Als Händler haben Sie die Möglichkeit, Preisanpassungen (Auf- oder Abschläge) an Ihre Kunden weiterzureichen. Konfigurieren Sie dazu den gewünschten Betrag in der Modulkonfiguration. Preisanpassungen werden als separate Position im Checkout und der Bestellung ausgewiesen.

> Beachten Sie, dass ein Abschlag/Rabatt maximal bis zur Höhe des ursprünglich konfigurierten Basispreises für die Versandkosten angewendet wird. Die Summe aus Basispreis und Preisanpassung wird niemals 0 (null) unterschreiten.

Die benannten Services sind nur durch Käufer im Checkout wählbar. Sie können nicht bei Admin-Bestellungen gebucht werden. Beim Erstellen des Paketscheins können zuvor gewählte Services ggf. abgewählt werden, Service-Details wie z.B. der gewählte Ablageort können jedoch nicht verändert werden.

### Zubuchbare Services für Händler

Neben den im Checkout verfügbaren Services, die sich an Käufer richten, bietet GLS auch zubuchbare Services für Händler an. In der Extension _GLS Shipping_ sind folgende Services für Händler umgesetzt:

* Bei Buchung des _LetterboxService_ stellt GLS auf Wunsch ohne Empfänger-Unterschrift direkt in den Briefkasten zu.
* Bei Buchung des _ShopReturnService_ erhalten Sie zusätzlich zum regulären Paketschein auch ein Retouren-Paketschein, den Sie dem Paket beilegen können. Im Fall einer Retoure kann der Empfänger seine Rücksendung in einem der über 5.500 GLS PaketShops abgeben.

Die benannten Services können beim Erstellen des Paketscheins im Packaging-Popup gewählt werden:

> :exclamation: Screenshot -> ![de__additional_services](uploads/596cc5548124645dd319921c48d312c1/de__additional_services.png)

Um die wiederholte Service-Auswahl zu vereinfachen, können Vorgabewerte für _LetterboxService nutzen_ und _Retoureschein ins Paket legen_ in der Modulkonfiguration eingestellt werden:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Standardeinstellungen für die Paketscheinerstellung
```

![gls_national_label_retoure](uploads/79ba78ab3eba5a9897b93c3848143fd1/gls_national_label_retoure.png)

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

Im Popup Fenster wird der Link zur [GLS Sendungsverfolgung](https://gls-group.eu/GROUP/en/parcel-tracking) angezeigt.

![gls_tracking_information](uploads/613665cda6cdb0c53e3622ae5a72d1c7/gls_tracking_information.png)

### Massenverarbeitung von Sendungen (Mass-Action)

Das manuelle Erstellen von Sendungen kann für Händler mit einem hohen Sendungsvolumen zeitaufwändig sein. Um dieses Problem zu lösen, ermöglicht die Extension die Massenverarbeitung von Sendungen, entweder manuell oder vollautomatisch.

Für beide Varianten müssen Produktattribute und Standardeinstellungen in der Modulkonfiguration (zusätzliche Services, Zolleinstellungen usw.) korrekt festgelegt worden sein. Sendungen, die eine Händlerinteraktion erfordern (z.B. weil das Artikelgewicht nicht im Katalog konfiguriert ist), können nicht über die Massenverarbeitung verarbeitet werden.

Um mehrere bestimmte Bestellungen manuell zu verarbeiten, navigieren Sie zur Bestellliste, wählen Sie die zu verarbeitenden Bestellungen aus und verwenden Sie die Massenaktion _Sendungen erstellen_:

![gls_shipments_grid_mass_create](uploads/3b6c707106539b3acfc8778466994fc5/gls_shipments_grid_mass_create.png)

Um alle wartenden Bestellungen automatisch zu verarbeiten
* [richten Sie Cronjobs ein](https://devdocs.magento.com/guides/v2.3/config-guide/cli/config-cli-subcommands-cron.html#create-or-remove-the-magento-crontab) und
* konfigurieren Sie die automatische Label-Erstellung unter
  ```
  Stores → Konfiguration → Verkäufe → Versandmethoden → Allgemeine Konfiguration → Einstellungen für automatische Sendungserstellung
  ```

Wenn Sie Cronjobs für die vollautomatische Verarbeitung verwenden, wird dringend empfohlen, den Versandstatus im Auge zu behalten, um eine Anhäufung fehlgeschlagener Sendungen zu vermeiden.

### Stornieren von Sendungen

Alle über den GLS Shipping-Webservice erstellten Labels (vom Merchant zum Empfänger) werden zum nächsten Datum Ihres individuellen Abrechnungszeitpunktes in Rechnung gestellt - unabhängig davon, ob sie tatsächlich verwendet werden oder nicht.

Vor diesem jeweiligen individuellen Zeitpunkt, können sie Labels kostenlos stornieren. 

Um die Label einer Sendung zu stornieren, rufen Sie die Seite mit den Versanddetails auf und klicken Sie in der Symbolleiste der Hauptaktionen auf die Schaltfläche *Versandaufträge stornieren*:

```
Verkäufe → Lieferungen → Ansehen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen
```

Return Labels werden generell erst berechnet, sofern Sie durch den Empfänger in Anspruch genommen wurden.

> :exclamation: **GLS Kontext**

Wenn die Stornierung der Trackingnummern über Webservice nicht fehlgeschlagen ist, werden alle für diese Sendung erstellten Versandlabels storniert und entfernt. Es ist nicht möglich, einzelne Label einer Lieferung mit mehreren Paketen zu stornieren, da Magento es nicht erlaubt, sie einzeln neu zu erstellen.

Beachten Sie, dass in seltenen Fällen einer teilweisen Stornierung (d.h. einige der Trackingnummern konnten storniert werden, andere jedoch nicht) die Label dennoch aus dem System gelöscht werden.

### Überblick über den Label-Status von Bestellungen
Der Magento-Bestellstatus gibt nicht an, ob für eine Bestellung ein *Versandlabel* erstellt wurde oder nicht. Dafür fügt die Extension der Bestellliste eine separate Spalte *Label Status* hinzu. 

Die möglichen Einträge sind:

* *Ausstehend*: Versandlabel wurden storniert oder noch nicht erstellt. (Grau)
* *Teilweise*: Versandlabel wurden für einige der bestellten Artikel erstellt. (Gelb)
* *Verarbeitet*: Versandlabel wurden für alle bestellten Artikel erstellt. (Grün)
* *Fehlgeschlagen*: Versandlabel-Erstellung wurde versucht, ist aber fehlgeschlagen. (Rot)

Damit der Label-Status in der Tabelle angezeigt wird, muss die Spalte in den Einstellungen aktiviert werden:

![gls_orders_grid_label_status_column](uploads/fc61401368b56d8577b4427d448575ef/gls_orders_grid_label_status_column.png)

Um nach bestimmten Zuständen zu suchen kann die Filterfunktion genutzt werden:

![gls_orders_grid_label_status_filter](uploads/9ae1df615138ea7b7d7632d1469c8046/gls_orders_grid_label_status_filter.png)

Das Icon zeigt auf den ersten Blick den jeweiligen Label Status:

![gls_orders_grid_label_status](uploads/15c6029527b8b54e21f17e098e0e7aaf/gls_orders_grid_label_status.png)


## Datenschutz

> :exclamation: **GLS Kontext**

GLS Shipping sendet Käufer bzw. Empfängerdaten und Angabe zur Ausführung des Versands an den Webservice der GLS WebAPI:

* Um verfügbare Zusatzservices im Checkout zu ermitteln, wird die **Postleitzahl** übertragen
* Um ein Versandlabel zu erstellen, wird die **Empfängeradresse** übertragen
* Wenn der Dienst *FlexDeliveryService* ausgewählt wurde, wird die **E-Mail-Adresse** übertragen
* Wenn der Service *DepositService* ausgewählt wurde, wird der angegebene **Ablageort** übertragen
* Um ein Retourenlabel zu buchen, wird die **Empfängeradresse** übertragen

> :exclamation: **GLS Kontext**

Zusätzlich zum Standard Magento Datenbank-Schema speichert die Extension folgende Kundendaten in den genannten Datenbank-Tabellen:

* `xxx_recipient_street`: Das `sales_order_address.street` Feld, aufgeteilt in Straßenname, Hausnummer, Adresszusatz
* `xxx_quote_address_shipping_option_selection` und `xxx_order_address_shipping_option_selection`: Details zu Zusatzservices, die im Checkout gewählt wurden, z.B.
    * Wenn der Service *DepositService* ausgewählt wurde, wird der angegebene **Ablageort** gespeichert

Wenn die Protokollierung (Logging) aktiviert wurde, können die GLS-Logdateien im Magento-Logverzeichnis ebenfalls die oben genannten Daten enthalten. Die Protokollierung sollte nur zur Fehlerbehebung aktiviert sein, und die Log sollten regelmäßig gelöscht werden.


## Fehlerbehebung

Die Spalte *Label Status* in der Bestellliste zeigt an, wenn eine Labelerstellung fehlgeschlagen ist. In diesem Abschnitt werden verschiedene Möglichkeiten zum Aufspüren und Beheben von Fehlerursachen beschrieben. Falls Sie Fragen haben, die in diesem Abschnitt nicht beantwortet wurden, schauen Sie bitte in das [Support Portal (FAQ)](http://gls.support.netresearch.de/).

### Webservice-Antworten prüfen

Fehlermeldungen vom GLS WebAPI Webservice werden zu den Bestellkommentaren hinzugefügt.

> :exclamation: Screenshot -> ![de__error_message_comments_history](uploads/66c31b5d7aada044c9c4cfbce53b3837/de__error_message_comments_history.png)

Die Genauigkeit der Fehlermeldungen hängt von der Art des Fehlers ab. Wenn nur eine allgemeine Fehlermeldung erscheint, kann die genaue Fehlerursache ermittelt werden, indem die Bestellung einzeln (von Hand) verarbeitet wird:

* Wenn Sie eine Bestellung manuell über das Packaging-Popup versenden, wird die Fehlermeldung des Webservices sofort angezeigt.

  > :exclamation: Screenshot -> ![de__error_message_packaging_popup](uploads/af721e668f9f08f3c4910b28290851ee/de__error_message_packaging_popup.png)

* Beim Nutzung der Massenaktion *Sendungen erstellen* werden die Fehlerursachen für die jeweilige Bestellung über der Auftragsliste angezeigt.

  > :exclamation: Screenshot -> ![de__error_message_orders_grid](uploads/35abbca43771acd173478790af4c2a8e/de__error_message_orders_grid.png)


### Log-Dateien prüfen

Die GLS Shipping Extension kann so konfiguriert werden, dass die Webservice-Kommunikation protokolliert wird. Navigieren Sie zur Modulkonfiguration und aktivieren Sie die Protokollierung (Logging).

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Allgemeine Einstellungen → Protokollierung
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Allgemeine Einstellungen → Log-Level
```

Die *Protokollierungsstufe* filtert die Meldungen je nach Schweregrad:

* Fehler: Requests, bei denen die Label-Erstellung fehlgeschlagen ist
* Info: *Fehler* + *Warnungen* + erfolgreiche Label-Erstellungen ohne Probleme (alle API-Aktivitäten)
	* Das Log-Level Info sollte nur beim Lösen von Problemen eingestellt werden, da dies zu sehr großen Log-Dateien führen kann.

![gls_logging](uploads/e1ef35164feca3ee1a96d0fc4a5cb070/gls_logging.png)

> :exclamation: **GLS Kontext***

Die Log-Dateien liegen im Magento Log-Verzeichnis:
* `var/log/gls_paket.log`

### Fehler beheben

Sobald die Fehlerursache bekannt ist, können die Daten korrigiert werden, um ein Label zu erstellen. Die relevanten Daten für die Erstellung von Labels sind:

* Modulkonfiguration
* Adressen (Absender und Empfänger)
* Versandoptionen

Stellen Sie in der **Modulkonfiguration** sicher, dass Ihre die notwendigen Kontodaten Ihres GLS-Geschäftskunde-Vertrages (GLS WebAPI User, Passwort, Kunden-ID, Kontakt-ID) korrekt konfiguriert sind.

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Allgemeine Einstellungen → Kontoeinstellungen
```

> :exclamation: **GLS Kontext***

Die **Empfängeradresse** des Käufers kann im Abschnitt *Adressinformationen* der Bestellung bearbeitet werden. Durch Bearbeiten der Adresse wird ein Mechanismus ausgelöst, mit dem die Straßenadresse in separate Felder für Straßenname, Hausnummer und Adresszusatz aufgeteilt wird. Wenn dieser Mechanismus fehlschlägt oder nicht zum gewünschten Ergebnis führt, kann die geteilte Adresse manuell nachbearbeitet werden.

> :exclamation: Screenshot -> ![de__address_edit](uploads/0f114519790decccf88065410ba0a9b9/de__address_edit.png)


**Versandoptionen** (z.B. falsches Gewicht oder ungültige Serviceauswahl bzw. -kombination) können korrigiert werden, indem eine Bestellung manuell über das Packaging-Popup verarbeitet wird.


## Deinstallation

Ausführliche Anweisungen zur Deinstallation des Moduls finden Sie in der Datei `README.md`. 

## Technischer Support

Wenn Sie Fragen haben oder auf Probleme stoßen, werfen Sie bitte zuerst einen Blick in das Support-Portal (FAQ): https://gls.support.netresearch.de

Sollte sich das Problem damit nicht beheben lassen, können Sie das Support-Team über das o.g. Portal oder per Mail unter <gls.support@netresearch.de> kontaktieren.
