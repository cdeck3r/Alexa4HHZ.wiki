Um die Lambdafunktion in Amazon AWS Konsole zu erstellen, wurde ein „AWS edukative Konto“ benötigt. Der Zugriff auf das AWS edukative Konto wird gewährt in dem sich mithilfe eines Users und Password angemeldet wird. Nach erfolgreicher Anmeldung wird den AWS Dienst Lambda ausgewählt.
![aws_1](https://user-images.githubusercontent.com/58879759/93714564-dd382600-fb63-11ea-9340-d3177c4b8353.JPG)
Es wird ein neues Fenster geöffnet. In diesem Fenster wird auf "create function" geklickt.
![aws_2](https://user-images.githubusercontent.com/58879759/93714706-dbbb2d80-fb64-11ea-9f51-38564d4b77ed.JPG)
Es öffnet sich ein Fenster, wo der Funktionsname und das Java Runtime Environment(JRE) angegeben werden. JRE 11 wurde als Runtime verwendet. Als Funktionsname wurde lambda4Alexa4HHZ gegeben.
![aws_3](https://user-images.githubusercontent.com/58879759/93714805-4ff5d100-fb65-11ea-939a-9f6c06a5b0a4.JPG)
Unten auf diese Seite wird "create a new role  basic lambda permission“ ausgewählt. Mit dem Klick auf "Create function" wird die Funktion erstellt.
![aws_4](https://user-images.githubusercontent.com/58879759/93714942-45880700-fb66-11ea-987d-62200f6f788a.JPG)
Um die Funktion an das Alexa Skill zu binden, wird auf "add trigger" geklickt.
![aws_5](https://user-images.githubusercontent.com/58879759/93714986-a44d8080-fb66-11ea-89ca-0af40f80c252.JPG)
Als Trigger wurde Alexa Skills Kit ausgewählt. Im Feld „Skill ID“ wird die Alexa4HHZ Skill ID eingegeben und mit "add" bestätigt.
![aws_7](https://user-images.githubusercontent.com/58879759/93715130-ae23b380-fb67-11ea-88ac-a1593f142e83.JPG)
Diese Skill ID wird vom Alexa Developer Konsole kopiert. Siehe nachfolgende Abbildung.
![aws_6](https://user-images.githubusercontent.com/58879759/93715051-1cb44180-fb67-11ea-8b01-343a64e95cba.JPG)
 Im nächsten Schritt wird die ID der Lambda Funktion im von der AWS Konsole kopiert.Diese wird in Alexa Developer Konsole eingegeben.
![aws_8](https://user-images.githubusercontent.com/58879759/93715222-64879880-fb68-11ea-91dc-bdf06d4a4859.JPG)
Dazu wird in Alexa Developer Konsole den Reiter „endpoint“ ausgewählt und im Feld „Default Region“ eingegeben. Mit dem Klick auf „save endpoints“ wird die Konfiguration gespeichert.
![aws_9](https://user-images.githubusercontent.com/58879759/93715314-de1f8680-fb68-11ea-9037-2f58a782922e.JPG)
Der Java Händler wird nun konfiguriert. Es handelt sich um die Hauptklasse, die gestartet wird, wenn die Lambdafunktion getriggert wird. Für diese Einstellung wird in AWS Konsole nach unten zu „Basisc Settings“ gescrollt und auf „edit“ geklickt.
![aws_10](https://user-images.githubusercontent.com/58879759/93715414-6dc53500-fb69-11ea-8f20-17238f1b5433.JPG)
Die Hauptklasse de.hhz.alexa.calender.CalendarStreamHandler wird eingegeben.
![aws_11](https://user-images.githubusercontent.com/58879759/93715458-a36a1e00-fb69-11ea-82ea-ff01d016ab1f.JPG)



