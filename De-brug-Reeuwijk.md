Dit is het bedrijf waar mijn moeder werkt, [de Brug](https://www.zalencentrumdebrug.nl/) . ik wist dat deze site niet echt goed was maar ik was benieuwd tot welk extent daarom heb ik het op meerdere factors getest.

## Geen JS
De pagina bestaat dan gewoon niet meer....

<img src="https://github.com/Seijno/break-the-web/assets/104066080/9a021f31-099a-4337-93df-c5fa16fab741" width=400 height=300>

<img src="https://github.com/Seijno/break-the-web/assets/104066080/63d58ce9-c89d-4c42-82e0-6efea2bdfc16" width=400 height=300> 

## Tabs
Voor een of andere reden begint de tab op deze site bij de informatie en locatie van het bedrijf, hierna gaat het naar de inhoud en na dat alles naar het hoofd menu.

![image](https://github.com/Seijno/break-the-web/assets/104066080/fc9798a0-4437-4cf7-8558-f24f50464ac6)

## Lighthouse

### performance

<img src="https://github.com/Seijno/break-the-web/assets/104066080/496c166a-0a26-4131-89da-bf20a83b41b1" width=600 height=400>

Dit komt voornamelijk door Teveel ongebruikte code, afbeeldingen die teveel ruimte gebruiken en SJ executie tijd (de hele site draait erop)

### toegankelijkheid

<img src="https://github.com/Seijno/break-the-web/assets/104066080/95d0cda1-62f5-4a01-8bd2-ba9737e5234b" width=600 height=400>

Zoals wat er staat komt dit door gebrek aan alt text in images, geen goede benaming voor links en natuurlijk de tabs die niet zo goed werken als zou moeten.

### best practises

<img src="https://github.com/Seijno/break-the-web/assets/104066080/0f59ce61-890c-4ffd-a193-664639288026" width=600 height=400>

Wat mij hier verbaast(of juist niet) is dat het op dit moment niet beschermd wordt en dat ze een API gebruiken die in korte tijd niet meer bruikbaar is.

### SEO

<img src="https://github.com/Seijno/break-the-web/assets/104066080/646a9101-53e8-4dac-9ba7-82bce548d0a3" width=600 height=400>

Wat hier staat snap ik volledig, de images hebben een alt text nodig voor mensen die niet kunnen zien en afhankelijk zijn van screen readers. Ook kan deze site wel een html en PE (Progressive Enhancement) update gebruiken. Helaas snap ik de `rel=canonical` nog niet.


