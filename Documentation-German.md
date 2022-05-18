<span class="toc-anchor anchor-level-1" id="gls-shipping-f%C3%BCr-magento-2"></span>
# GLS Shipping für Magento 2

Anbieter des Plugins: **GLS Germany GmbH & Co. OHG**

<div class="toc">
<ul>
<li>
<a href="#gegenstand-des-plugins">Gegenstand des Plugins</a>
</li>
<li>
<a href="#vorbemerkung">Vorbemerkung</a>
</li>
<li>
<a href="#installation">Installation</a>
</li>
<li>
<a href="#anforderungen-f%C3%BCr-den-betrieb">Anforderungen für den Betrieb</a>
</li>
<li>
<a href="#szenarien">Szenarien</a>
<ul>
<li>
<a href="#checkout-mit-gls-shipping">Checkout mit GLS Shipping</a>
<ul>
<li>
<a href="#store-konfiguration">Store-Konfiguration</a>
</li>
<li>
<a href="#konfiguration-der-versandkosten">Konfiguration der Versandkosten</a>
</li>
<li>
<a href="#modulkonfiguration">Modulkonfiguration</a>
</ul>
</li>
<li>
<a href="#nutzung-von-nachnahme-%28cash-on-delivery%2C-cod%29">Nutzung von Nachnahme (Cash on Delivery, CoD)</a>
</li>
<li>
<a href="#erstellen-eines-nationalen-versandauftrags">Erstellen eines nationalen Versandauftrags</a>
</li>
<li>
<a href="#erstellen-eines-internationalen-versandauftrags">Erstellen eines internationalen Versandauftrags</a>
</li>
<li>
<a href="#zugriff-auf-versandlabel">Zugriff auf Versandlabel</a>
</li>
<li>
<a href="#zubuchbare-services-f%C3%BCr-paketempf%C3%A4nger">Zubuchbare Services für Paketempfänger</a>
</li>
<li>
<a href="#zubuchbare-services-f%C3%BCr-h%C3%A4ndler">Zubuchbare Services für Händler</a>
</li>
<li>
<a href="#sendungsverfolgung-%28tracking%29">Sendungsverfolgung (Tracking)</a>
</li>
<li>
<a href="#massenverarbeitung-von-sendungen-%28mass-action%29">Massenverarbeitung von Sendungen (Mass-Action)</a>
</li>
<li>
<a href="#stornieren-von-sendungen">Stornieren von Sendungen</a>
</li>
<li>
<a href="#%C3%BCberblick-%C3%BCber-den-label-status-von-bestellungen">Überblick über den Label-Status von Bestellungen</a>
</ul>
</li>
<li>
<a href="#datenschutz">Datenschutz</a>
</li>
<li>
<a href="#fehlerbehebung">Fehlerbehebung</a>
<ul>
<li>
<a href="#webservice-antworten-pr%C3%BCfen">Webservice-Antworten prüfen</a>
</li>
<li>
<a href="#log-dateien-pr%C3%BCfen">Log-Dateien prüfen</a>
</li>
<li>
<a href="#fehler-beheben">Fehler beheben</a>
</ul>
</li>
<li>
<a href="#deinstallation">Deinstallation</a>
</li>
<li>
<a href="#technischer-support">Technischer Support</a>
</li>
</ul>
</div>

<span class="toc-anchor anchor-level-2" id="gegenstand-des-plugins"></span>
## Gegenstand des Plugins

Das offizielle Plugin _GLS Shipping_ für Magento 2 ermöglicht es Ihnen, GLS als Versandart zusammen mit zubuchbaren Services im Checkout anzubieten. Die anschließende Bestellabwicklung mit GLS-Paketscheindruck erfolgt direkt aus dem Magento-Händlerbereich. Die Extension integriert dazu die GLS WebAPI für die Paketverarbeitung und -stornierung in die Auftragsverarbeitung von Magento.

Bitte beachten Sie, dass _GLS Shipping_ ein Plugin für Kunden der **GLS Germany GmbH & Co. OHG** mit Versandursprung in Deutschland ist.

<span class="toc-anchor anchor-level-2" id="vorbemerkung"></span>
## Vorbemerkung

In der Dokumentation verwendete Bezeichnungen in deutscher Sprache (insbesondere Pfadangaben) können je nach verwendetem Sprachpaket leicht abweichen. Beispiel:

```
Stores → Konfiguration → Verkäufe → Versandmethoden
Stores → Konfiguration → Umsatz → Versandmethoden
```

<span class="toc-anchor anchor-level-2" id="installation"></span>
## Installation

Die Extension _GLS Shipping_ für Magento 2 besteht aus mehreren Paketen. Als Integrator erhalten Sie das Composer-Package `gls/shipping-m2` vom [Magento Marketplace](https://marketplace.magento.com/gls-shipping-m2.html). Weitere benötigte Pakete werden als Abhängigkeiten mit installiert. Fahren Sie mit der [Installation über den Magento Extension Manager](https://docs.magento.com/marketplace/user_guide/buyers/install-extension.html) fort oder nutzen Sie die [Befehlszeilen-Installationsprozedur](https://devdocs.magento.com/extensions/install/).

Die Schritte zur Installation finden Sie auch in der Datei `README.md` des Moduls.

Es wird empfohlen, das ergänzende Modul [`netresearch/module-shipping-inventory`](https://packagist.org/packages/netresearch/module-shipping-inventory) zu installieren, falls die Anpassung des Multi-Source-Lagerbestands (Magento Inventory, MSI) während der Erstellung von Sendungen und Versandetiketten nicht korrekt funktioniert.

<span class="toc-anchor anchor-level-2" id="anforderungen-f%C3%BCr-den-betrieb"></span>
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

<span class="toc-anchor anchor-level-2" id="szenarien"></span>
## Szenarien

Im folgenden Abschnitt werden allgemeine Anwendungsfälle für die Versandabwicklung beschrieben. Die einzelnen Kapitel erläutern die Anforderungen und Abläufe.

<span class="toc-anchor anchor-level-3" id="checkout-mit-gls-shipping"></span>
### Checkout mit GLS Shipping

<span class="toc-anchor anchor-level-4" id="store-konfiguration"></span>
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

<span class="toc-anchor anchor-level-4" id="konfiguration-der-versandkosten"></span>
#### Konfiguration der Versandkosten

Die Extension _GLS Shipping_ stellt keine eigene Versandkostenkonfiguration bereit. Stattdessen kann eine beliebige installierte Versandmethode nach Ihren individuellen Anforderungen konfiguriert und mit GLS verknüpft werden. Navigieren Sie dazu zum Abschnitt _Versandarten_. Im folgenden Beispiel wird die integrierte Versandmethode _Flat Rate (Festpreis)_ verwendet.

Gehen Sie in die Konfiguration der Versandart _Flat Rate_ / _Einheitspreis_:

```
Stores → Konfiguration → Verkäufe → Versandarten → Flat Rate (Einheitspreis)
```

Konfigurieren Sie die Kosten entsprechend der Optionen der Versandart. Hier wird der Versandpreis festgelegt, der dem Käufer berechnet werden wird. Stellen Sie sicher, dass die für _GLS Shipping_ zu verwendende Versandart (in diesem Beispiel _Flat Rate_ / _Einheitspreis_) **nicht aktiviert** ist. _GLS Shipping_ bedient sich der hier definierten Werte auch im deaktivierten Zustand. Andernfalls bieten Sie diese Versandmethode im Checkout zusätzlich parallel als eigenständige Methode (dann ohne die Möglichkeit, nachfolgend GLS-Paketscheine zu erstellen) an.

![gls_flatrate_settings](uploads/6e5be0bc0444ff49f2756c997998b478/gls_flatrate_settings.png)

Die Vorbereitung anderer Versandmethoden für die Verwendung mit GLS Shipping ist gleichermaßen vorzunehmen. Es kann nur eine Versandmethode mit GLS Shipping verknüpft werden.

<span class="toc-anchor anchor-level-4" id="modulkonfiguration"></span>
#### Modulkonfiguration

Navigieren Sie in die Konfiguration der Versandart _GLS Shipping_:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping
```

Aktivieren Sie im Abschnitt _Allgemeine Einstellungen_ die Versandart mit der Checkbox "GLS als Versandart im Checkout anbieten". Beachten Sie, dass dies nur die Verfügbarkeit der Versandart im Checkout steuert. Funktionen, die nach der Auftragserteilung erfolgen (Versandabwicklung und Sendungsverfolgung), sind unabhängig von dieser Einstellung verfügbar.

![gls_general_settings_activation](uploads/c29f1d63985e1f3cf307ec13bd59a9c1/gls_general_settings_activation.png)

Wählen Sie im Abschnitt _Checkout-Darstellung_ die Offline-Versandart aus, die für die Kostenberechnung vorbereitet worden ist (in diesem Beispiel _Flatrate_).

![gls_checkout_display](uploads/cd867b1bf3e3f38da9414dff47c30968/gls_checkout_display.png)

In diesem Bereich können Sie bei Bedarf auch den Titel der Versandart ändern, der dem Käufer im Checkout angezeigt wird.

<span class="toc-anchor anchor-level-3" id="nutzung-von-nachnahme-%28cash-on-delivery%2C-cod%29"></span>
### Nutzung von Nachnahme (Cash on Delivery, CoD)

GLS bietet die Zustellung von Sendungen per Nachnahme (Cash on Delivery) an. 

Der eingezogene Betrag wird auf das bei GLS hinterlegte Bankkonto überwiesen. Bitte wenden Sie sich an Ihren zuständigen GLS-Kontakt, um Ergänzungen oder Änderungen hinsichtlich der hinterlegten Bankdaten zu bewirken.

Installierte Zahlarten müssen für die Verwendung mit _GLS Shipping_ eindeutig als Nachnahmezahlarten gekennzeichnet sein. Wenn der Käufer eine Bestellung mit einer dieser Zahlarten aufgibt, dann ist auf dem Versandetikett ein Nachnahme-Indikator zu sehen, und der Paketbote holt die Zahlung beim Empfänger ab.

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung
```

![gls_cod_settings](uploads/66c2cde7ffa94ba44523c891d631ae6b/gls_cod_settings.png)

Wählen Sie im Feld "Nachnahmezahlungsmethoden" diejenigen Zahlarten aus, für die bei Erstellung des Paketscheins der Nachnahme-Service gebucht werden soll. Im Feld "Verwendungszweck Nachnahmezahlung" können Sie einen Text für den Verwendungszweck festlegen, der bei Buchung des Nachnahmebetrags auf Ihr Konto angegeben werden soll. Die Platzhalter werden dabei durch konkrete Werte entsprechend der jeweiligen Bestellung ersetzt.

Beachten Sie, dass Zahlarten, die als Nachnahme gekennzeichnet sind, im Checkout automatisch ausgeblendet werden, wenn:
* Nachnahmezahlungen für das Empfängerland nicht verfügbar sind oder
* Zusatzservices gewählt wurden, die mit Nachnahme nicht kompatibel sind (z.B. Zustellung an Ablageort)

> Beachten Sie, dass Nachnahmesendungen nicht in mehrere Teilsendungen (Partial Shipments) aufgeteilt werden können.

<span class="toc-anchor anchor-level-3" id="erstellen-eines-nationalen-versandauftrags"></span>
### Erstellen eines nationalen Versandauftrags

Sobald die [Konfiguration der Extension](#checkout-mit-gls-shipping) vollständig ist, können Bestellungen mit Versand über GLS angelegt werden.

![gls_orders_grid](uploads/a8b9bb5a4321055d5ec27fdf6106f1e8/gls_orders_grid.png)

Für diese Bestellungen erstellen Sie den Paketschein, indem Sie im Magento-Händlerbereich die Bestellung öffnen und anschließend zur Seite _Neue Sendung_ navigieren. Wählen Sie dort die zu versendenden Artikel aus und aktivieren Sie die Checkbox _Versandetikett erstellen_.

```
Verkäufe → Bestellungen → Ansehen → Versenden
```

Wenn Sie auf die Schaltfläche _Lieferschein erstellen…_ / _Versand übermitteln…_ klicken, wird das Packaging-Popup geöffnet. Dort können die für die Sendung ausgewählten Artikel einzelnen Paketen zugeordnet und weitere Sendungsoptionen festgelegt werden.

![gls_new_shipment](uploads/63c6270f618535290c1ade4e14c09dbf/gls_new_shipment.png)

> Beachten Sie, dass die Zuordnung von Artikeln zu verschiedenen Paketen zu mehreren Paketscheinen ohne Bezug zueinander führt. Sogenannte *Multi-Colli*-Sendungen werden derzeit nicht von GLS Shipping unterstützt.

Das Packaging-Popup ist mit Standardwerten aus dem Katalog (Produktattribute, z.B. Gewicht) und der Store-Konfiguration (z.B. Gewichtseinheit) vorbelegt. Wenn alles richtig eingestellt ist, ist der Paketschein nur einen Klick entfernt: Überprüfen Sie die Paket-Einstellungen und klicken Sie auf die Schaltfläche "Versandetikett erstellen".

![gls_packaging_popup_domestic](uploads/f993d6499de9a43354d74f6bfc8be2ed/gls_packaging_popup_domestic.png)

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

![gls_predefined_packages](uploads/41193e712cf6418bca9ff793bacc7c41/gls_predefined_packages.png)

Die auf dem Paketschein aufgedruckte Absenderadresse ist bei GLS hinterlegt. Alternativ können Sie auch den in der Store-Konfiguration eingestellten Versandursprung als Absenderadresse verwenden.

Wählen Sie dazu in der Modulkonfiguration die Einstellung "Verwende alternative Adresse für Versender":

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Standardeinstellungen für die Paketscheinerstellung
```

Wenn bereits eine Sendung (Lieferung) ohne Buchung eines Paketscheins erstellt wurde, können Sie das Packaging-Popup auch nachträglich aufrufen:

```
Verkäufe → Lieferungen → Anzeigen → Versand und Tracking Information → Versandetikett erstellen...
Verkäufe → Bestellungen → Anzeigen → Lieferungen → Anzeigen → Versand und Tracking Information → Versandetikett erstellen...
```

<span class="toc-anchor anchor-level-3" id="erstellen-eines-internationalen-versandauftrags"></span>
### Erstellen eines internationalen Versandauftrags

Die Erstellung einer internationalen Sendung ähnelt einer [nationalen Sendung](#erstellen-eines-nationalen-versandauftrags). Zusätzlich erscheint im Packaging-Popup das Eingabefeld _Incoterm_. Für dieses Feld kann über die Modulkonfiguration ein Vorgabewert festgelegt werden:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Standardeinstellungen für die Paketscheinerstellung → Frankatur
```

> Der Incoterm 18 ist rein für den Versand nach UK bestimmt (Waren mit Wert bis 135 GBP). Dieser Wert sollte deshalb nur als Default für die autom. Mass.-Actions, wenn dies das auch tatsächlich Ihren Anwendungsfall entspricht. Für andere Zielrelationen hat der Incoterm 18 keine Funktion.

<span class="toc-anchor anchor-level-3" id="zugriff-auf-versandlabel"></span>
### Zugriff auf Versandlabel

Auf die Versandlabel-PDFs kann einzeln oder gesammelt für mehrere Lieferungen zugegriffen werden (Massenaktion).

Um das Label für eine einzelne Lieferung zu öffnen, gehen Sie auf die Lieferungs-Detailseite und klicken Sie im Abschnitt _Versand- und Tracking-Informationen_ auf _Versandetikett drucken_.

```
Verkäufe → Lieferungen → Ansehen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen
```

![gls_print_label](uploads/56a31abcbe31c9c455d6370a51cc8d8e/gls_print_label.png)

![gls_national_label](uploads/fb12399b642bd2281a3ac224bc846095/gls_national_label.png)

Zum gemeinsamen Öffnen der Paketscheine mehrerer Lieferungen
* gehen Sie in die Liste der Bestellungen oder der Lieferungen,
* wählen Sie die gewünschten Bestellungen oder Lieferungen,
* wählen Sie die _Massenverarbeitung -> Versandetiketten drucken_.

```
Verkäufe → Lieferungen
```

![gls_print_label_shipments_bulk](uploads/4add66551b4d1f9c0ac34379c2fa6208/gls_print_label_shipments_bulk.png)

```
Verkäufe → Bestellungen
```

![gls_print_label_orders_bulk](uploads/bd7a66b3c344bbd46e228e59c4a9cab4/gls_print_label_orders_bulk.png)

> Beachten Sie, dass hiermit nur die Versandlabel geöffnet werden können, die bereits von der GLS WebAPI abgerufen worden sind.

<span class="toc-anchor anchor-level-3" id="zubuchbare-services-f%C3%BCr-paketempf%C3%A4nger"></span>
### Zubuchbare Services für Paketempfänger

GLS bietet Paketempfängern [zubuchbare Services](https://www.gls-pakete.de/geschaeftlich-versenden/versand-national) an. In der Modulkonfiguration können Sie festlegen, welche Services im Checkout angeboten werden sollen:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Versandoptionen für Käufer im Checkout
```

![gls_checkout_services](uploads/173ba74aa52ba77dee592932d289e83e/gls_checkout_services.png)

* Der Service _FlexDeliveryService_ überträgt die E-Mail-Adresse des Käufers an GLS. GLS informiert Ihre Empfänger über die voraussichtliche Zustellung und stellt eine Vielzahl an Zustelloptionen zur Verfügung.
* Mit _DepositService_ können Käufer einen alternativen Ablageort für ihre Lieferung angeben. GLS stellt das Paket am vom Empfänger gewünschten Ort ab.
* Mit _Guaranteed24Service_ können Käufer die garantierte Zustellung am nächsten Werktag (außer samstags) deutschlandweit mit Ausnahme von Inseln veranlassen. Voraussetzung dafür ist, dass die Bestellung noch am selben Tag an GLS übergeben wird. Bis zu welchem Zeitpunkt Sie dies gewährleisten können stellen Sie in der Modulkonfiguration unter "Späteste Bestellzeit für taggleichen Versand" ein.

Zubuchbare Services können sich auf die tatsächlich anfallenden Versandkosten auswirken. Als Händler haben Sie die Möglichkeit, Preisanpassungen (Auf- oder Abschläge) an Ihre Kunden weiterzureichen. Konfigurieren Sie dazu den gewünschten Betrag in der Modulkonfiguration. Preisanpassungen werden als separate Position im Checkout und in der Bestellung ausgewiesen.

> Beachten Sie, dass ein Abschlag/Rabatt maximal bis zur Höhe der ursprünglich konfigurierten Versandkosten angewendet wird. Die Summe aus Basispreis und Preisanpassung wird niemals 0 (null) unterschreiten.

Die benannten Services sind nur durch Käufer im Checkout wählbar. Sie können nicht bei Admin-Bestellungen gebucht werden. Beim Erstellen des Paketscheins können zuvor gewählte Services ggf. abgewählt werden, Service-Details wie z.B. der gewählte Ablageort können hingegen nicht verändert werden.

<span class="toc-anchor anchor-level-3" id="zubuchbare-services-f%C3%BCr-h%C3%A4ndler"></span>
### Zubuchbare Services für Händler

Neben den im Checkout verfügbaren Services, die sich an Käufer richten, bietet GLS auch zubuchbare Services für Händler an. In der Extension _GLS Shipping_ sind folgende Services für Händler umgesetzt:

* Bei Buchung des _LetterboxService_ stellt GLS auf Wunsch ohne Empfänger-Unterschrift direkt in den Briefkasten zu. Die Zustellung in den Briefkasten ist natürlich nur für Sendungen möglich, die in einen Briefkasten passen. Die Entscheidung hierzu obliegt dem Händler.
* Bei Buchung des _ShopReturnService_ erhalten Sie zusätzlich zum regulären Paketschein auch ein Retouren-Paketschein, den Sie dem Paket beilegen können. Im Fall einer Retoure kann der Empfänger seine Rücksendung in einem der über 5.500 GLS PaketShops abgeben.

Die benannten Services können beim Erstellen des Paketscheins im Packaging-Popup gewählt werden:

![gls_addional_services_merchant_popup](uploads/7f7d5dfa95c6c018d40de4bd587dc44a/gls_addional_services_merchant_popup.png)

Um die wiederholte Service-Auswahl zu vereinfachen, können Vorgabewerte für "LetterboxService nutzen" und "Retoureschein ins Paket legen" in der Modulkonfiguration eingestellt werden:

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Standardeinstellungen für die Paketscheinerstellung
```

![gls_addional_services_merchant](uploads/ccd8ef1455e331051bf6abdb3bcf11aa/gls_addional_services_merchant.png)

![gls_national_label_retoure](uploads/79ba78ab3eba5a9897b93c3848143fd1/gls_national_label_retoure.png)

Als Empfänger der Retoure wird standardmäßig der in der Store-Konfiguration eingestellte Versandursprung an die GLS WebAPI übertragen. Sollten Sie eine davon abweichende Adresse für Rücksendungen verwenden wollen, können Sie die Einstellung "Verwende alternative Adresse für Retouren" in der Modulkonfiguration anwählen und dort Ihre Rücksendeadresse hinterlegen.

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Standardeinstellungen für die Paketscheinerstellung
```

<span class="toc-anchor anchor-level-3" id="sendungsverfolgung-%28tracking%29"></span>
### Sendungsverfolgung (Tracking)

Den Versandfortschritt können Käufer und Händler über die GLS-Sendungsverfolgung nachvollziehen. Auf den Link zur Sendungsverfolgung kann über das Magento Tracking-Popup zugegriffen werden:

Admin-Panel Benutzer:

```
Verkäufe → Bestellungen → Ansehen → Abschnitt Versandinformationen → Bestellung verfolgen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen → Versand und Trackinginformationen → Sendung verfolgen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen → Versand und Trackinginformationen → [Tracking-Nummer]
Verkäufe → Lieferungen → Ansehen → Versand und Trackinginformationen → Diese Sendung verfolgen
Verkäufe → Lieferungen → Ansehen → Versand und Trackinginformationen → [Tracking-Nummer]
```

Registrierte Benutzer im Shop-Frontend:

```
Mein Konto → Meine Bestellungen → Lieferungen → Alle Sendungen verfolgen
Mein Konto → Meine Bestellungen → Lieferungen → Diese Sendung verfolgen
Mein Konto → Meine Bestellungen → Lieferungen → [Tracking-Nummer]
```

Gäste im Shop-Frontend:

```
Bestellungen und Retouren → Lieferungen → Alle Sendungen verfolgen
Bestellungen und Retouren → Lieferungen → Diese Sendung verfolgen
Bestellungen und Retouren → Lieferungen → [Tracking-Nummer]
```

![gls_tracking_information](uploads/613665cda6cdb0c53e3622ae5a72d1c7/gls_tracking_information.png)

<span class="toc-anchor anchor-level-3" id="massenverarbeitung-von-sendungen-%28mass-action%29"></span>
### Massenverarbeitung von Sendungen (Mass-Action)

Das manuelle Erstellen von Sendungen kann für Händler mit einem hohen Sendungsvolumen zeitaufwändig sein. Um dieses Problem zu lösen, ermöglicht die Extension die Massenverarbeitung von Sendungen, entweder selektiv oder vollautomatisch.

Für beide Varianten müssen Produktattribute und Standardeinstellungen in der Modulkonfiguration (zusätzliche Services, Zolleinstellungen usw.) korrekt festgelegt worden sein. Sendungen, die eine Händlerinteraktion erfordern (weil erforderliche Sendungsoptionen nicht vorkonfiguriert sind), können nicht über die Massenverarbeitung verarbeitet werden.

Um ausgewählte Bestellungen manuell zu verarbeiten, navigieren Sie zur Bestellliste, wählen Sie die zu verarbeitenden Bestellungen aus und verwenden Sie die Massenaktion "Sendungen erstellen":

![gls_shipments_grid_mass_create](uploads/98133e21319aad8ae24c4512561c1267/gls_shipments_grid_mass_create.png)

Um sämtliche ausstehende Bestellungen automatisch zu verarbeiten, [richten Sie Cron-Jobs ein](https://devdocs.magento.com/guides/v2.4/config-guide/cli/config-cli-subcommands-cron.html#create-or-remove-the-magento-crontab) und konfigurieren Sie die automatische Erstellung von Paketscheinen:

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Massenverarbeitung → Automatische Erzeugung von Versandetiketten
```

Wenn Sie Cron-Jobs für die vollautomatische Sendungsverarbeitung verwenden, wird dringend empfohlen, den [Label-Status](#%C3%BCberblick-%C3%BCber-den-label-status-von-bestellungen) im Auge zu behalten, um eine Anhäufung fehlgeschlagener Sendungen zu vermeiden.

<span class="toc-anchor anchor-level-3" id="stornieren-von-sendungen"></span>
### Stornieren von Sendungen

Die Kosten für über die GLS WebAPI gebuchte Paketscheine werden zum Termin Ihrer nächsten Abrechnung fällig – unabhängig davon, ob sie tatsächlich verwendet wurden oder nicht. Davon ausgenommen sind Retouren-Paketscheine. Diese werden erst berechnet, nachdem sie durch den Empfänger tatsächlich in Anspruch genommen wurden.

Reguläre Paketscheine können vor dem Eintreten des Abrechnungszeitpunkts kostenlos storniert werden. Rufen Sie dazu im Magento-Händlerbereich die Detailseite eines Lieferscheins auf und betätigen Sie die Schaltfläche "Versandaufträge stornieren":

```
Verkäufe → Lieferungen → Ansehen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen
```

Wenn die Stornierung der Sendung über die GLS WebAPI erfolgreich war, dann werden Sendungsnummer und Paketschein vom Lieferschein entfernt. Falls eine Sendung in mehrere Paketescheine aufgeteilt worden ist, dann werden alle am Lieferschein hinterlegten Sendungsnummern storniert. Selektives Stornieren von Paketscheinen ist nicht möglich, da Magento es nicht erlaubt, sie einzeln neu zu erstellen.

> Beachten Sie, dass im seltenen Fall einer teilweise erfolgreichen Stornierung (d.h. einige der Sendungsnummern konnten storniert werden, andere jedoch nicht) dennoch alle Paketscheine aus dem System gelöscht werden.

<span class="toc-anchor anchor-level-3" id="%C3%BCberblick-%C3%BCber-den-label-status-von-bestellungen"></span>
### Überblick über den Label-Status von Bestellungen

Der Magento-Bestellstatus gibt nicht an, ob für eine Bestellung ein Paketschein erstellt wurde oder nicht. Zu diesem Zweck fügt die Extension der Bestellliste eine separate Spalte _Label Status_ hinzu. 

Die möglichen Ausprägungen sind:

* *Ausstehend*: Versandlabel wurden storniert oder noch nicht erstellt. (Grau)
* *Teilweise*: Versandlabel wurden für einige der bestellten Artikel erstellt. (Gelb)
* *Verarbeitet*: Versandlabel wurden für alle bestellten Artikel erstellt. (Grün)
* *Fehlgeschlagen*: Versandlabel-Erstellung wurde versucht, ist aber fehlgeschlagen. (Rot)

Damit der Label-Status in der Liste angezeigt wird, muss die Spalte in den Einstellungen aktiviert werden:

![gls_orders_grid_label_status_column](uploads/fc61401368b56d8577b4427d448575ef/gls_orders_grid_label_status_column.png)

Um nach bestimmten Zuständen zu suchen, kann die Filterfunktion genutzt werden:

![gls_orders_grid_label_status_filter](uploads/9ae1df615138ea7b7d7632d1469c8046/gls_orders_grid_label_status_filter.png)

Das Icon zeigt auf den ersten Blick den jeweiligen Label Status:

![gls_orders_grid_label_status](uploads/15c6029527b8b54e21f17e098e0e7aaf/gls_orders_grid_label_status.png)

<span class="toc-anchor anchor-level-2" id="datenschutz"></span>
## Datenschutz

GLS Shipping sendet Daten des Empfängers zur Durchführung des Versands an die GLS WebAPI:

* Um einen Paketschein zu erstellen, wird die **Empfängeradresse** übertragen.
* Wenn der Dienst *FlexDeliveryService* ausgewählt wurde, dann wird die **E-Mail-Adresse** übertragen.
* Wenn der Service *DepositService* ausgewählt wurde, dann wird der angegebene **Ablageort** übertragen.
* Um einen Retouren-Paketschein zu buchen, wird die **Empfängeradresse** übertragen.

Zusätzlich zum Standard Magento Datenbank-Schema speichert die Extension Kundendaten in folgenden Datenbank-Tabellen:

* `nrshipping_recipient_street`: Das `sales_order_address.street` Feld, aufgeteilt in Straßenname, Hausnummer, Adresszusatz
* `nrshipping_quote_address_shipping_option_selection` und `nrshipping_order_address_shipping_option_selection`: Details zu Zusatzservices, die im Checkout gewählt wurden, z.B.
    * **Ablageort** für *DepositService*
    * **E-Mail-Adresse** für *FlexDeliveryService*

Wenn das Logging (Protokollierung der Webservice-Kommunikation) aktiviert wurde, dann enthalten die Log-Dateien im Magento-Logverzeichnis ebenfalls die oben genannten Daten. Die Protokollierung sollte nur zur Fehlerbehebung aktiviert sein, und die Log-Dateien sollten regelmäßig gelöscht werden.

<span class="toc-anchor anchor-level-2" id="fehlerbehebung"></span>
## Fehlerbehebung

Die Spalte *Label Status* in der Bestellliste zeigt an, wenn die Paketscheinerstellung fehlgeschlagen ist. In diesem Abschnitt werden verschiedene Möglichkeiten zum Aufspüren und Beheben von Fehlerursachen beschrieben. Falls Sie Fragen haben, die in diesem Abschnitt nicht beantwortet werden, schauen Sie bitte in das [Support Portal (FAQ)](http://gls.support.netresearch.de/).

<span class="toc-anchor anchor-level-3" id="webservice-antworten-pr%C3%BCfen"></span>
### Webservice-Antworten prüfen

Wenn Sie eine Bestellung manuell über das Packaging-Popup versenden, wird die Webservice-Fehlermeldung sofort angezeigt.

![gls_error_message_packaging_popup](uploads/20cf128568cfe2c9f77a5bb45eda6df9/gls_error_message_packaging_popup.png)

Bei Nutzung der Massenaktion "Sendungen erstellen" werden die Fehlerursachen für die jeweilige Bestellung über der Bestellliste angezeigt.

![gls_error_message_orders_grid](uploads/5935b867545b888eca09173de5bc8124/gls_error_message_orders_grid.png)

Zudem werden Fehlermeldungen im Rahmen der Massenverarbeitung zu den Bestellkommentaren hinzugefügt, was insbesondere bei der vollautomatischen Sendungserstellung mittels Cron-Job nützlich ist.

![gls_error_message_comments_history](uploads/dbc91a6e88c8981eba3c4d62d611b7be/gls_error_message_comments_history.png)

<span class="toc-anchor anchor-level-3" id="log-dateien-pr%C3%BCfen"></span>
### Log-Dateien prüfen

Die GLS Shipping Extension kann so konfiguriert werden, dass die Webservice-Kommunikation protokolliert wird. Navigieren Sie zur Modulkonfiguration und aktivieren Sie die Protokollierung (Logging).

```
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Allgemeine Einstellungen → Logging
Stores → Konfiguration → Verkäufe → Versandmethoden → GLS Shipping → Allgemeine Einstellungen → Log-Level
```

Das *Log-Level* filtert die Meldungen je nach Schweregrad:

* Fehler: fehlgeschlagene WebAPI-Aktionen
* Info: fehlgeschlagene und erfolgreiche WebAPI-Aktionen (alle API-Aktivitäten)

> Beachten Sie, dass das Log-Level "Info" nur beim Lösen von Problemen eingestellt werden sollte, da dies zu sehr großen Log-Dateien führen kann.

![gls_logging](uploads/e1ef35164feca3ee1a96d0fc4a5cb070/gls_logging.png)

Die Log-Dateien liegen im Magento Log-Verzeichnis:
* `var/log/gls_shipping.log`

<span class="toc-anchor anchor-level-3" id="fehler-beheben"></span>
### Fehler beheben

Stellen Sie zunächst sicher, dass Ihre Zugangsdaten zur GLS WebAPI [im Modul hinterlegt](#anforderungen-für-den-betrieb) sind.

Weist die Fehlermeldung nicht auf ein generelles Verbindungsproblem sondern auf eine konkrete Bestellung hin, dann kann die Ursache in der Regel durch eine Korrektur der Sendungsdaten behoben werden. Für die Erstellung von Paketscheinen relevante Eingabedaten werden aus der Store-Konfiguration, der Modulkonfiguration, der Absender- und Empfängeradresse sowie dem Produktkatalog bezogen.

* Die Absenderadresse, falls übertragen, wird in den Magento-Versandeinstellungen konfiguriert.
* Die Empfängeradresse kann über die Detailseite der Bestellung oder des Lieferscheins bearbeitet werden.
* Sonstige Sendungsoptionen können bei der manuellen Paketscheinerstellung im Packaging-Popup angepasst werden.

<span class="toc-anchor anchor-level-2" id="deinstallation"></span>
## Deinstallation

Ausführliche Anweisungen zur Deinstallation des Moduls finden Sie in der Datei `README.md`. 

<span class="toc-anchor anchor-level-2" id="technischer-support"></span>
## Technischer Support

Wenn Sie Fragen haben oder auf Probleme stoßen, werfen Sie bitte zuerst einen Blick in das Support-Portal (FAQ): https://gls.support.netresearch.de

Sollte sich das Problem damit nicht beheben lassen, können Sie das Support-Team über das o.g. Portal oder per Mail unter <gls.support@netresearch.de> kontaktieren.
