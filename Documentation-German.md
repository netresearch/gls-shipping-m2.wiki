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

> Screenshot -> ![de__account_settings](uploads/828834a62423715425a8ca765f37e311/de__account_settings.png)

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

Die Versandkosten richten sich nach Ihrem individuellen Vertrag. Konfigurieren Sie die Kosten je nach Möglichkeit der Versandart. Hier wird der Versandpreis festgelegt, der dem Kunden berechnet wird.

Tragen Sie einen Namen ein, der dem Käufer im Checkout angezeigt werden soll. Stellen Sie sicher, dass die Versandart (in diesem Beispiel _Flat Rate_) **nicht aktiviert** ist.

> Screenshot -> ![de__flatrate_settings](uploads/1fb03d3039d62a3fa47deae1dbcf51cf/de__flatrate_settings.png)