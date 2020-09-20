# Erstellung der Funktion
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
Mit dem Klick auf „save“ wird die Konfiguration gespeichert.

# Erstellung der Rechte für den Zugriff auf die Datenbank
Damit die Lambda Funktion auf die Datenbank zugriffen kann, muss dazu Rechte erstellt und vergeben werden.
Dazu wird unter den Reiter „service“  AIM ausgewählt.
![aws_12](https://user-images.githubusercontent.com/58879759/93715702-38214b80-fb6b-11ea-97e5-4d388e25fac0.JPG)
Als nächstes wird unter „access management“ auf „policies“ geklickt. Um eine neue Rechte zu erstellen, wird auf dem „create policy“ geklickt. Damit die Lambdafunktion die Datenbanktabelle „Events“ lesen, schreiben, aktualisieren und löschen kann, wird der unterstehende JSON Code in JSON Editor eingefügt. Die Datenbanktabelle wird später erstellt.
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
 Die grün markiert ID ist die User ID. Diese ist ein Teil der ID von der Lambdafunktion.
![aws_13](https://user-images.githubusercontent.com/58879759/93715808-e4fbc880-fb6b-11ea-8d5d-8cf2c43e3ff4.JPG)
Mit dem Klick auf „Review policy“ wird der Name der Richtlinie eingegeben. Als Name wurde „dynamoDbPolicy“ vergeben. Mit dem Klick auf „create policy“ wird die Richtlinie erstellt.
![aws_14](https://user-images.githubusercontent.com/58879759/93716151-58063e80-fb6e-11ea-8209-c1f9575c1699.JPG)
Als nächstes wird eine Rolle erstellt, die diese Richtlinie verwenden wird. Dazu wird unter „access management“ den Reiter „Role“ ausgewählt. Dann wird auf „create role“ geklickt. Es öffnet sich ein Fenster. Der Type der Entität wird ausgewählt und dann auf "next permission" geklickt. Siehe nachfolgende Abbildung.
![aws_15](https://user-images.githubusercontent.com/58879759/93716243-f98d9000-fb6e-11ea-9815-e002ef9b9c41.JPG)

Im nächsten Fenster wird die oben erstellte Richtlinie „dynamoDbPolicy“ gesucht und ausgewählt. 
![aws_16](https://user-images.githubusercontent.com/58879759/93716597-0b703280-fb71-11ea-9ce4-99d241bd3a59.JPG)
Mit dem Klick Auf „next Tag“ dann auf „review“ wird Zur Rollendetail geführt.
![aws_17](https://user-images.githubusercontent.com/58879759/93716629-25aa1080-fb71-11ea-996e-6b2217066663.JPG)
Im Feld „name“ wird der Name myAlexa4HHZLambdaRole zur Rolle vergeben. Mit dem Klick auf „create role“ wird die Regel erstellt. 
![aws_18](https://user-images.githubusercontent.com/58879759/93716674-728de700-fb71-11ea-8f71-75831064609b.JPG)
Zum Schluss wird die Regel in die oben erstellte Lambdafunktion unter dem Menu Punkt „Basic Settings“ hinzugefügt. Mit dem Klick auf „save“ wird die Konfiguration gespeichert.
# Erstellung der Datenbanktabelle
Um die Datenbanktabelle zu erstellen wir in AWS Konsole den Dienst DynamoDB ausgewählt.
![aws_19](https://user-images.githubusercontent.com/58879759/93716984-19bf4e00-fb73-11ea-80cb-a917f5ed961c.JPG)
Dann wird auf „create table“ gekickt. Als Name der Datenbanktabelle wird „Events“ ausgewählt. Als primäre Schlüssel wurde „id“ eingegeben und „userEmail“ als Sortierungsschlüssel.
![aws_20](https://user-images.githubusercontent.com/58879759/93717029-60ad4380-fb73-11ea-9422-fda7e2153a9e.JPG)
Mit dem Klick auf „create“ wird die Tabelle erstellt.
# Upload der Java Applikation
Nachdem die Lambdafunktion erstellt und konfiguriert wurde, wurde die Java Applikation hochgeladen. Dazu wurde in AWS Konsole die oben erstellte Lambdafunktion ausgewählt. 
![aws_21](https://user-images.githubusercontent.com/58879759/93717144-1b3d4600-fb74-11ea-8b19-3d592a992943.JPG)
Unter dem drop down Menu „action“, wird „upload a file .zip or .jar“ ausgewählt. Mit dem Klick auf „Upload“ wurde die .jar Datei auf dem PC ausgewählt. Mit dem Klick auf „save“ wird die Applikation hochgeladen.
![aws_23](https://user-images.githubusercontent.com/58879759/93717283-1af17a80-fb75-11ea-9824-e64e11e7d882.JPG)












