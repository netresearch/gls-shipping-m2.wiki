# GLS Shipping (Official) für Magento 2

Die Extension GLS Shipping (Official) für Magento 2 bietet ihnen verschiedene Versandarten im Bestellprozess an. Die anschließende Bestellabwicklung mit GLS-Paketscheindruck kann direkt aus Magento heraus erfolgen. Die Extension integriert dazu die GLS WebAPI für die Paketverarbeitung und -stornierung in den Auftragsverarbeitungs Workflow von Magento.

Bitte beachte, GLS Shipping ist ein Plugin für Kunden der **GLS Germany GmbH & Co. OHG**.


## Inhalt

[[_TOC_]]

## Vorbemerkung

Bitte beachten Sie, dass in der Dokumentation in deutscher Sprache die benannten Magento Standard Bezeichnungen (z.B. Pfadangaben) je nach dem von Ihnen verwendeten deutschen Sprachpaket leicht abweichen können. Eigene Modul spezifische Übersezungen bringt die Extension selbst mit.

Exemplarisch:
```
Stores → Konfiguration → Verkäufe → Versandmethoden
Stores → Konfiguration → Umsatz → Versandmethoden
```

## Installation

> :exclamation: **GLS Kontext**

Die Extension GLS Shipping (Official) für Magento 2 besteht aus ... . Als Integrator erhalten Sie das [Composer-Package](...) `...` vom [Magento Marketplace](https://marketplace.magento.com/gls-shipping-m2.html). Fahren Sie mit der [Installation über den Magento Extension Manager](https://docs.magento.com/marketplace/user_guide/buyers/install-extension.html) fort oder nutzen Sie die [Befehlszeilen-Installationsprozedur](https://devdocs.magento.com/extensions/install/).

Weitere Informationen zur Installation des Moduls finden Sie in der Datei `README.md`.


## Anforderungen für Produktivbetrieb

Die Extension kommuniziert mit den Webservices der GLS WebAPI. Die Integration kann im Sandbox-Modus getestet werden.

Um die Extension im Produktivbetrieb nutzen zu können, ist ein Vertrag als GLS-Geschäftskunde erforderlich. 

Sie sind noch kein GLS-Geschäftskunde und möchten ein individuelles Angebot erhalten? Nutzen Sie einfach die Option, welche für Sie am bequemsten ist:
* [GLS-Geschäftskunde werden Online Formular](https://www.gls-pakete.de/geschaeftlich-versenden/geschaeftskunde-werden)
* E-Mail an telesales@gls-germany.com
* +49 (0) 6677 / 646 38 6000 (Mo.–Fr. 8:00 – 17:00 Uhr)

Die folgenden Angaben sind zur Konfiguration der Extension erforderlich:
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

Um GLS Shipping für Kunden anbieten zu können, muss mindestens eine Versandmethode konfiguriert und mit der Extension verknüpft sein. Navigieren Sie zum Konfigurieren einer Versandart zum Abschnitt _Versandarten_. Im folgenden Beispiel wird die integrierte Versandmethode _Flat Rate (Festpreis)_ verwendet.

Gehen Sie in die Konfiguration der Versandart _Flat Rate_ / _Einheitspreis_:

```
Stores → Konfiguration → Verkäufe → Versandarten → Flat Rate (Einheitspreis)
```

Die Versandkosten richten sich nach Ihrem individuellen Vertrag. Konfigurieren Sie die Kosten je nach Möglichkeit der Versandart. **Hier wird der Versandpreis festgelegt, der dem Kunden berechnet wird**.

* Tragen Sie einen Namen ein, der dem Käufer im Checkout angezeigt werden soll. 
* Stellen Sie sicher, dass die Versandart (in diesem Beispiel _Flat Rate_ / _Einheitspreis_) **nicht aktiviert** ist. Die Versandmethode _GLS Shipping_ bedient sich den hier definierten Werte auch im deaktivierten Zustand. Anderenfalls bieten Sie diese Standard Magento Versandmethode im Checkout zusätzlich parallel als eigenständige Methode (dann ohne GLS Verknüpfung) an.

![gls_flatrate_settings](uploads/c18c86606c218d42268bbe3fd33a8ae0/gls_flatrate_settings.png)

Verknüpfung für GLS Shipping auf Basis anderer Versandmethoden funktionieren adäquat. Es kann nur eine Versandmethoden mit GLS Shipping verknüpft sein.


#### Modulkonfiguration

Navigieren Sie in die Konfiguration der Versandart _GLS Shipping_:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping
```

Aktivieren Sie im Abschnitt _Allgemeine Einstellungen_ die Versandart mit der Checkbox _GLS als Versandart im Checkout anbieten_. Beachten Sie, dass dies nur die Verfügbarkeit der Versandart im Checkout steuert. Funktionen, die nach der Auftragserteilung erfolgen (z.B. Versandabwicklung, Sendungsverfolgung/Tracking), sind unabhängig von dieser Einstellung verfügbar.

![gls_general_settings_activation(uploads/c29f1d63985e1f3cf307ec13bd59a9c1/gls_general_settings_activation.png)

Wählen Sie im Abschnitt _Checkout-Darstellung_ die Offline-Versandart aus, die für die Kostenberechnung verwendet werden soll (in diesem Beispiel _Flat Rate_).

![gls_checkout_display](uploads/cd867b1bf3e3f38da9414dff47c30968/gls_checkout_display.png)

### Nutzung von Nachnahme (Cash on Delivery, CoD)

GLS Shipping bietet die Zustellung von Paketsendungen per Nachnahme (Cash on Delivery) an. Der eingezogene Betrag wird auf das im GLS Buisness Customer Portal hinterlegte Standard-Bankkonto überwiesen.

#### Bankkonto einrichten

> :exclamation: Kontext bei GLS ???

Gehen Sie im xxx Geschäftskundenportal in den Abschnitt:

```
Versenden → Administration → Nachnahmeeinstellungen
```

> :exclamation: Screenshot -> ![de__cod_bank_account](uploads/a1b91b7458fc3be478ef501f91534d36/de__cod_bank_account.png)

Um eingehende Zahlungen den Bestellungen zuordnen zu können, kann in der Modulkonfiguration der *Verwendungszweck* (mit Platzhaltern) eingegeben werden. Diese Informationen erscheinen auf dem Kontoauszug.

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung → Verwendungszweck Nachnahmezahlung
```

> :exclamation: Screenshot -> ![de__cod_reason_for_payment](uploads/766e52969ca9e5df525c39a0e96e70b4/de__cod_reason_for_payment.png)

> Beachten Sie, dass der GLS Shipping Webservice hier maximal 70 Zeichen akzeptiert. Konfigurieren Sie die Platzhalter so, dass die Gesamtlänge diese Grenze nicht überschreitet. Anderenfalls werden Teile des Verwendungszwecks abgeschnitten.

#### Zahlarten zuweisen

In der Standardkonfiguration von Magento müssen Zahlungsarten eindeutig als Nachnahmezahlungen definiert sein. Wenn der Kunde eine Bestellung mit einer dieser Zahlarten aufgibt, ist auf dem Versandetikett ein Nachnahme-Indikator (:exclamation: **GLS Kontext**) zu sehen, und der Paketbote holt die Zahlung beim Empfänger ab.

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung → Nachnahmezahlungsmethoden
```

Wählen Sie die Zahlart(en) für Nachnahmezahlungen aus.

![gls_cod_settings](uploads/66c2cde7ffa94ba44523c891d631ae6b/gls_cod_settings.png)

Zahlarten, die hier mit Nachnahme verknüpft wurden, werden im Checkout automatisch ausgeblendet, wenn:
* Nachnahmezahlungen für das Empfängerland nicht verfügbar sind, oder
* Zusatzservices gewählt wurden, die mit Nachnahme nicht kompatibel sind (z.B. Zustellung an Nachbarn)

> Beachten Sie, dass Nachnahmesendungen nicht in mehrere Teilsendungen (Partial Shipments) aufgeteilt werden können.

### Erstellen eines nationalen Versandauftrags

Sofern die [Konfiguration der Extension](#checkout-mit-gls-business-shipping) vollständig ist, können Bestellungen mit der Versandart GLS Shipping angelegt werden.

> :exclamation: Screenshot -> ![de__orders_grid](uploads/6d6d434505dd1b72564ad2cb2d14c819/de__orders_grid.png)

Um ein Versandlabel zu erstellen, muss eine _Sendung_ (Lieferung) im Adminpanel erstellt werden.

Navigieren Sie zur Seite _Neue Sendung_, wählen Sie die zu versendenden Artikel aus und aktivieren Sie die Checkbox _Versandetikett erstellen_ (Create shipping labels).

```
Verkäufe → Bestellungen → Ansehen → Versenden
```

Wenn Sie auf die Schaltfläche _Lieferschein erstellen…_ / _Versand übermitteln..._ (Submit shipment) klicken, wird das Packaging-Popup geöffnet. Hier können die Sendungen einzelnen Paketen zugeordnet und die Parameter angegeben werden.

![gls_packaging_popup_clicktoopen](uploads/7ce351c6dbc7103a2e1ca4c7d3d912cc/gls_packaging_popup_clicktoopen.png)

> Beachten Sie, dass die Zuordnung von Artikeln zu verschiedenen Paketen zu mehreren Versandlabeln ohne Bezug zueinander führt. Sogenannte *Multi-Colli*-Sendungen werden derzeit nicht von GLS Shipping unterstützt.

Das Packaging-Popup ist mit Standardwerten aus dem Katalog (Produktattribute z.B. Gewicht) und der Store-Konfiguration vorbelegt. Wenn alles richtig eingestellt ist, ist das Versandetikett nur einen Klick entfernt: Überprüfen Sie die Paket-Einstellungen und klicken Sie auf die Schaltfläche "Versandetikett erstellen".

![gls_packaging_popup](uploads/aa9a50fa28d9406d5c5c5b8c66e07cc1/gls_packaging_popup.png)

Für nationale Sendungen sind die wichtigsten Parameter:
* Artikelgewicht
* Versandprodukt
* Verpackungsgewicht (Tara)

Das Artikelgewicht kann (und sollte) im Produktkatalog verwaltet werden:

```
Katalog → Produkte → Bearbeiten → Gewicht
```

![gls_product_weight](uploads/57668af98894a2b7a59651ca91fca1d6/gls_product_weight.png)

Für nationale Sendungen stehen folgende Versandprodukte zur Verfügung:

> :exclamation: **GLS Kontext**

[**BusinessParcel**](https://www.gls-pakete.de/geschaeftlich-versenden/versand-national) für Sendungen bis 40 kg
* Breite: max. 80 cm | Höhe: max. 60 cm | Länge: max. 200 cm | Gurtmaß: max. 300 cm (Umfang des Paketes zzgl. längste Seite)

Verpackungsgewicht und -abmessungen können in der Modulkonfiguration eingestellt werden:

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung → Pakete
```

> Wenn bereits eine Sendung (Lieferung) ohne Buchung eines GLS Versandetiketts erstellt wurde, können Sie das Packaging-Popup auch nachträglich über die Seite mit den Sendungsdetails aufrufen:

```
Verkäufe → Lieferungen → Anzeigen → Versand und Tracking Information → Versandetikett erstellen...
Verkäufe → Bestellungen → Anzeigen → Lieferungen → Anzeigen → Versand und Tracking Information → Versandetikett erstellen...
```


### Erstellen eines internationalen Versandauftrags

> :exclamation: **GLS Kontext -> entfernt** 


### Zugriff auf Versandlabel

Auf die Versandlabel-PDFs kann einzeln oder gesammelt für mehrere Lieferungen zugegriffen werden (Massenaktion).

Um das Label für eine einzelne Lieferung zu öffnen, gehen Sie auf die Lieferungs-Detailseite und klicken Sie im Abschnitt _Versand und Tracking-Informationen_ auf _Versandaufkleber drucken_.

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

Beachten Sie bitte, dass hiermit nur die Versandlabel geöffnet werden können, die bereits im Shopsystem angelegt sind.


### Zubuchbare Services (für Käufer)

GLS Shipping bietet Paketempfängern zubuchbare Services an. Mit der Extension können Händler dem Käufer diese Dienste über die Modulkonfiguration anbieten:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Versandoptionen für Käufer im Checkout
```

* Der Service _FlexDeliveryService_ überträgt die E-Mail-Adresse des Käufers an GLS. GLS informiert Ihre Empfänger über die voraussichtliche Zustellung und stellt eine Vielzahl an Zustelloptionen zur Verfügung.
* Mit _DepositService_ können Käufer einen alternativen Zustellort für ihre Lieferung angeben. GLS stellt das Paket am vom Empfänger gewünschten Ort ab.
* Mit _Guaranteed24Service_ können Käufer die garantierte Zustellung am nächsten Werktag (außer samstags) – deutschlandweit ordern.

Dieser zubuchbare Services erhöhen Ihres Zustellwahrscheinlichkeit oder sind ggf. mit zusätzlichen Kosten verbunden. Sie als Händler können die Nutzung dieser Services optionalen mit entsprechenden Preisanpassung (Auf- oder Abschläge) für Ihre Kunden belegen. Sofern genutzt, werden die Preisanpassung dem Bestellbetrag des Käufers hinzugefügt bzw. abgezogen, sowie als separate Position in der Bestellung angezeigt.

![gls_checkout_services](uploads/173ba74aa52ba77dee592932d289e83e/gls_checkout_services.png)

Zubuchbare Services sind nur für Käufer im Checkout verfügbar. Sie können nicht bei Admin-Bestellungen gebucht werden. Beim Erstellen des Versandlabels kann die Auswahl eines Käufers ggf. überregelt werden. (z.B. zur Auflösung von Konflikten bei Versandverzug)


### Buchen weiterer Services (für Händler)

Neben den Zusatzservices für Käufer (verfügbar im Checkout) ermöglich die GLS Shipping Extension einige [Zubuchbare Services](https://www.gls-pakete.de/geschaeftlich-versenden/versand-national) für Händler:

* Mit _LetterboxService_ stellt GLS auf Wunsch ohne Empfänger-Unterschrift direkt in den Briefkasten zu.
* Mit dem _beigelegtem GLS-Retourenlabel_ erstellen Sie den Retoureschein direkt mit der Labelerstellung und können diesen direkt ins Paket legen. Für den Retourenprozess kann der Empfänger sein Paket beliebig in einem der über 5.500 GLS PaketShops abgeben.

Beim Erstellen eines Versandlabels über das Packaging-Popup können Händler die gewünschten Services wählen:

> :exclamation: Screenshot -> ![de__additional_services](uploads/596cc5548124645dd319921c48d312c1/de__additional_services.png)

Um die wiederholte Service-Auswahl zu vereinfachen können Standardeinstellungen in der Modulkonfiguration gesetzt werden:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Standardeinstellungen für die Paketscheinerstellung → LetterboxService nutzen
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Standardeinstellungen für die Paketscheinerstellung → Retoureschein ins Paket legen
```

![gls_national_label_retoure](uploads/79ba78ab3eba5a9897b93c3848143fd1/gls_national_label_retoure.png)

> :exclamation: :mag_right: **Aktueller Stand Review**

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

> :exclamation: **GLS Kontext**

Alle über den GLS Shipping-Webservice erstellten Label sind nach ihrer Manifestation kostenpflichtig - unabhängig davon, ob sie tatsächlich verwendet werden oder nicht. Die Sendungsmanifestation erfolgt automatisch jeden Tag im GLS Geschäftskundenportal.

Solange Versandaufträge nicht manifestiert sind, können sie kostenlos storniert werden. Um die Label einer Sendung zu stornieren, rufen Sie die Seite mit den Versanddetails auf und klicken Sie in der Symbolleiste der Hauptaktionen auf die Schaltfläche *Versandaufträge stornieren*:

```
Verkäufe → Lieferungen → Ansehen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen
```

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
