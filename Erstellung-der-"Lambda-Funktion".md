# Erstellung der Funktion
Um die "Lambda-Funktion" in Amazon AWS Konsole zu erstellen, wurde ein „AWS edukative Konto“ benötigt. Der Zugriff auf das AWS edukative Konto wird gewährt in dem sich mithilfe eines Users und Password angemeldet wird. Nach erfolgreicher Anmeldung wird den AWS Dienst Lambda ausgewählt.
![aws_1](https://user-images.githubusercontent.com/58879759/93714564-dd382600-fb63-11ea-9340-d3177c4b8353.JPG)
Es wird ein neues Fenster geöffnet. In diesem Fenster wird auf "create function" geklickt.
![aws_2](https://user-images.githubusercontent.com/58879759/93714706-dbbb2d80-fb64-11ea-9f51-38564d4b77ed.JPG)
Es öffnet sich eine Seite, wo der Funktionsname und das Java Runtime Environment(JRE) angegeben werden. JRE 11 wurde als Runtime verwendet. Als Funktionsname wurde lambda4Alexa4HHZ vergeben.
![aws_3](https://user-images.githubusercontent.com/58879759/93714805-4ff5d100-fb65-11ea-939a-9f6c06a5b0a4.JPG)
Unten auf diese Seite wird "create a new role  basic lambda permission“ ausgewählt. Mit dem Klick auf "Create function" wird die Lambdafunktion erstellt.
![aws_4](https://user-images.githubusercontent.com/58879759/93714942-45880700-fb66-11ea-987d-62200f6f788a.JPG)
Um die Funktion an das Alexa Skill zu binden, wird auf "add trigger" geklickt.
![aws_5](https://user-images.githubusercontent.com/58879759/93714986-a44d8080-fb66-11ea-89ca-0af40f80c252.JPG)
Als Trigger wurde "Alexa Skills Kit" ausgewählt. Im Feld „Skill ID“ wird die Alexa4HHZ Skill-ID eingegeben und mit "add" bestätigt.
![aws_7](https://user-images.githubusercontent.com/58879759/93715130-ae23b380-fb67-11ea-88ac-a1593f142e83.JPG)
Die Skill-ID wird vom Alexa Developer Konsole kopiert. Siehe nachfolgende Abbildung.
![aws_6](https://user-images.githubusercontent.com/58879759/93715051-1cb44180-fb67-11ea-8b01-343a64e95cba.JPG)
 Im nächsten Schritt wird die ID der Lambdafunktion von der AWS Konsole kopiert. Diese wird in Alexa Developer Konsole im nächsten Schritt eingegeben.
![aws_8](https://user-images.githubusercontent.com/58879759/93715222-64879880-fb68-11ea-91dc-bdf06d4a4859.JPG)
Dazu wird in Alexa Developer Konsole den Reiter „endpoint“ ausgewählt und im Feld „Default Region“ diese ID eingegeben. Mit dem Klick auf „save endpoints“ werden die Daten übernommen.
![aws_9](https://user-images.githubusercontent.com/58879759/93715314-de1f8680-fb68-11ea-9037-2f58a782922e.JPG)
Der Händler wird nun konfiguriert. Es handelt sich um die Java Hauptklasse, die gestartet wird, wenn die Lambdafunktion getriggert ist. Zur Konfiguration wird in AWS Konsole unten bei "Basic Settings“ auf „edit“ geklickt.
![aws_10](https://user-images.githubusercontent.com/58879759/93715414-6dc53500-fb69-11ea-8f20-17238f1b5433.JPG)
Die Hauptklasse de.hhz.alexa.calender.CalendarStreamHandler wird dann im Feld "Name" eingegeben.
![aws_11](https://user-images.githubusercontent.com/58879759/93715458-a36a1e00-fb69-11ea-82ea-ff01d016ab1f.JPG)
Mit dem Klick auf „save“ wird die Konfiguration übernommen.

# Erstellung der Rechte für die Lambdafunktion
Damit die Lambdafunktion auf die Datenbank zugriffen darf, muss Zugriffsrechte erstellt werden.
Dazu wird der Dienst "AIM" in ASW management console gesucht und ausgewählt. Es wird ein neues Fenster geöffnet.
Als nächstes wird im Bereich „access management“ auf „policies“ geklickt. Um eine neue Richtlinie zu erstellen, wird auf dem „create policy“ geklickt. Damit die Lambdafunktion auf die Datenbanktabelle „Events“ die Operationen lesen, schreiben, aktualisieren und löschen durchführen kann, wird der unten vorbereitete JSON Code in JSON Editor eingefügt. Die Datenbanktabelle wird später erstellt.
```{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "dynamodb:BatchGetItem",
                "dynamodb:BatchWriteItem",
                "dynamodb:PutItem",
                "dynamodb:DeleteItem",
                "dynamodb:Scan",
                "dynamodb:Query",
                "dynamodb:UpdateItem",
                "dynamodb:DeleteTable",
                "logs:PutLogEvents",
                "dynamodb:CreateTable",
                "logs:CreateLogStream",
                "dynamodb:DescribeTable",
                "dynamodb:GetItem"
            ],
            "Resource": [
                "arn:aws:logs:us-east-1:473568582160:*",
                "arn:aws:dynamodb:us-east-1:473568582160:table/Events"
            ]
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "logs:CreateLogGroup",
            "Resource": "*"
        }
    ]
}
```
 Die grün markierte Stelle ist die User ID. Diese wird auch in der Lambdafunktion-ID gefunden.
![aws_13](https://user-images.githubusercontent.com/58879759/93715808-e4fbc880-fb6b-11ea-8d5d-8cf2c43e3ff4.JPG)
Mit dem Klick auf „Review policy“ soll der Name der Richtlinie eingegeben werden. Als Name wurde „dynamoDbPolicy“ eingegeben. Zum Schluss wird die Richtlinie erstellt indem auf „create policy“ gekilickt wird.
![aws_14](https://user-images.githubusercontent.com/58879759/93716151-58063e80-fb6e-11ea-8209-c1f9575c1699.JPG)
Als nächstes wird die Richtlinie einer Rolle zugewiesen. Zur Erstellung der Rolle wird unter im Bereich „access management“ den Reiter „Role“ ausgewählt. Dann wird auf „create role“ geklickt. Es öffnet sich ein Fenster. Der Type der Entität wird ausgewählt und dann auf "next permission" geklickt. Siehe nachfolgende Abbildung unten.
![aws_15](https://user-images.githubusercontent.com/58879759/93716243-f98d9000-fb6e-11ea-9815-e002ef9b9c41.JPG)

Im nächsten Fenster wird die oben erstellte Richtlinie(dynamoDbPolicy) gesucht und ausgewählt. 
![aws_16](https://user-images.githubusercontent.com/58879759/93716597-0b703280-fb71-11ea-9ce4-99d241bd3a59.JPG)
Mit dem Klick Auf „next Tag“ dann auf „review“ wird Zur Rollendetail geführt.
![aws_17](https://user-images.githubusercontent.com/58879759/93716629-25aa1080-fb71-11ea-996e-6b2217066663.JPG)
Im Feld „name“ wird der Rollename "myAlexa4HHZLambdaRole" vergeben. Mit dem Klick auf „create role“ wird die Rolle erstellt. 
![aws_18](https://user-images.githubusercontent.com/58879759/93716674-728de700-fb71-11ea-8f71-75831064609b.JPG)
Zum Schluss wird die Rolle zur oben erstellten Lambdafunktion unter dem Menu Punkt „Basic Settings“ hinzugefügt. Mit dem Klick auf „save“ wird die Konfiguration gespeichert.
# Erstellung der Datenbanktabelle
Um die Datenbanktabelle "Events" zu erstellen, wird zunächst in AWS Konsole den Dienst DynamoDB ausgewählt.
![aws_19](https://user-images.githubusercontent.com/58879759/93716984-19bf4e00-fb73-11ea-80cb-a917f5ed961c.JPG)
Danach wird auf „create table“ gekickt. Als Tabellenname wird „Events“ eingegeben. Als primäre Schlüssel wird „id“ eingegeben und „userEmail“ als Sortierungsschlüssel.
![aws_20](https://user-images.githubusercontent.com/58879759/93717029-60ad4380-fb73-11ea-9422-fda7e2153a9e.JPG)
Zum schluss wird die Tabelle erstellt indem auf „create“ geklickt wird.
# Hochladen der Backend Applikation
Nachdem die Lambdafunktion erstellt und konfiguriert ist, wird die Java Applikation fur die Funktion hochgeladen. Dazu wird in AWS Konsole die oben erstellte Lambdafunktion ausgewählt. 
![aws_21](https://user-images.githubusercontent.com/58879759/93717144-1b3d4600-fb74-11ea-8b19-3d592a992943.JPG)
Im drop down Menu „action“, wird „upload a file .zip or .jar“ ausgewählt. Mit dem Klick auf „Upload“ wird die .jar soll die JAR Datei auf dem PC ausgewählt werden. Mit dem Klick auf „save“ wird die Applikation hochgeladen.
![aws_23](https://user-images.githubusercontent.com/58879759/93717283-1af17a80-fb75-11ea-9824-e64e11e7d882.JPG)












