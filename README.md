# Inleiding tot het Struts 1.x-framework

👉 **Online cursus:**
[Inleiding tot het Struts 1.x-framework aan de hand van voorbeelden (december 2003)](https://stahe.github.io/nl-struts1x-dec-2003/)

---

## Doelstellingen

Dit project heeft tot doel de ontwikkelingsmethode **Struts 1.x** te verkennen, die voortkomt uit het Jakarta Struts-project van de **Apache Software Foundation**.

Struts biedt een standaardframework voor de ontwikkeling van Java-webapplicaties op basis van het **MVC-architectuurmodel (Model – View – Controller)**.

De leerdoelen zijn:

* De principes van het MVC-model begrijpen
* Een Java-webapplicatie correct structureren
* De presentatie, de applicatielogica en de toegang tot gegevens duidelijk van elkaar scheiden
* Deze architectuur implementeren met Servlets en JSP

---

## Het MVC-model

Het **MVC-model (Model–View–Controller)** heeft tot doel het volgende te scheiden:

| Laag             | Rol                  |
| ------------------ | --------------------- |
| **View (V)**        | Gebruikersinterface |
| **Controller (C)** | Applicatielogica   |
| **Model (M)**     | Toegang tot gegevens     |

Deze architectuur wordt ook wel **3-laagsarchitectuur** genoemd.

### 1️⃣ View – Gebruikersinterface

* Meestal een webbrowser
* Kan ook een stand-alone applicatie zijn
* Verzendt HTTP-verzoeken en zet de resultaten op een overzichtelijke manier weer;```
;```
### 2️⃣ Controller – Applicatielogica;```
;```
* Verwerkt de verzoeken van de gebruiker;```
* Coördineert de verwerkingen;```
* Maakt gebruik van businessklassen en gegevensbronnen;```
;```
### 3️⃣ Model – Gegevensbronnen

Kan bestaan uit:

* Databases
* Platbestanden
* Webservices
* LDAP-directory
* Elke andere persistente bron

Het belangrijkste doel van het MVC-model is het handhaven van een **sterke onafhankelijkheid** tussen deze drie lagen om de impact bij wijzigingen te beperken.

---

## MVC met Servlets en JSP

Wanneer MVC wordt toegepast met de klassieke Java EE-technologieën (Servlets + JSP), is de architectuur als volgt opgebouwd:

### 🔹 Controller

* Een **Servlet** fungeert als toegangspoort tot de applicatie
* Deze centraliseert de HTTP-verzoeken

### 🔹 Bedrijfslogica

* Een verzameling **bedrijfsclassen**
* Implementeert de functionele regels

### 🔹 Toegang tot gegevens

* **Gegevenstoegangsklassen (DAO)**
* Communiceren met databases of andere systemen

### 🔹 Weergaven

* **JSP**-pagina's
* Verantwoordelijk voor de presentatie

---

## Waarom Struts?

Struts formaliseert deze organisatie door:

* De controle over verzoeken te centraliseren
* Het beheer van acties te standaardiseren
* De scheiding van verantwoordelijkheden te vergemakkelijken
* Java-webapplicaties op een industriële manier te structureren

Het biedt zo een robuust raamwerk voor het ontwikkelen van webapplicaties die strikt voldoen aan de MVC-architectuur.

---

## Doelgroep

* Informaticastudenten
* Java-webontwikkelaars
* Mensen die de MVC-architectuur toegepast op webapplicaties willen begrijpen

---

## Betrokken technologieën

* Java
* Servlets
* JSP
* MVC-architectuur
* Struts 1.x-framework

---

## Licentie

Onderwijsmateriaal bestemd voor academisch gebruik.
