# **PostgreSQL Benachrichtigungssystem**



## Überblick

Dieses System ermöglicht es, in Echtzeit über Datenänderungen in bestimmten PostgreSQL-Tabellen informiert zu werden. Es verwendet PostgreSQL-Triggers und -Funktionen, um Benachrichtigungen als JSON über den NOTIFY-Mechanismus zu senden. Dies ist besonders nützlich für Anwendungen, die auf Datenänderungen reagieren müssen, wie Dashboards, Echtzeit-Analysewerkzeuge oder Audit-Logs.

Erstellen der Trigger-Funktionen
Die Basis des Systems sind zwei Arten von Trigger-Funktionen, die für zwei unterschiedliche Schemata (websocket_database und websocket_users) eingerichtet werden. Jede Funktion generiert eine Benachrichtigung mit Details zur Datenänderung.


## Für das Schema "websocket_database"


```

CREATE OR REPLACE FUNCTION websocket_database.notify_trigger_function_after()
RETURNS TRIGGER AS $$
BEGIN
  PERFORM pg_notify('notify_' || TG_TABLE_NAME, json_build_object(
    'table', TG_TABLE_NAME,
    'action', TG_OP,
    'data', CASE WHEN TG_OP = 'DELETE' THEN row_to_json(OLD) ELSE row_to_json(NEW) END
  )::text);
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

```



## Für das Schema "websocket_users"


```
CREATE OR REPLACE FUNCTION websocket_users.notify_trigger_function_after()
RETURNS TRIGGER AS $$
BEGIN
  PERFORM pg_notify('notify_' || TG_TABLE_NAME, json_build_object(
    'table', TG_TABLE_NAME,
    'action', TG_OP,
    'data', CASE WHEN TG_OP = 'DELETE' THEN row_to_json(OLD) ELSE row_to_json(NEW) END
  )::text);
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```



## Verknüpfen der Trigger mit den Tabellen

Nachdem die Trigger-Funktionen erstellt wurden, verknüpfen wir sie mit den entsprechenden Tabellen, um bei Datenänderungen Benachrichtigungen auszulösen.



## Beispiel für das Schema "websocket_database"


```
CREATE TRIGGER after_devices_action
AFTER INSERT OR UPDATE OR DELETE ON websocket_database.devices
FOR EACH ROW EXECUTE FUNCTION websocket_database.notify_trigger_function_after();
```

```
CREATE TRIGGER after_users_action
AFTER INSERT OR UPDATE OR DELETE ON websocket_users.users
FOR EACH ROW EXECUTE FUNCTION websocket_users.notify_trigger_function_after();
```



## Testen der Benachrichtigungen

Um die Benachrichtigungen zu testen, führen Sie Datenänderungen auf den überwachten Tabellen durch. Verwenden Sie zum Beispiel INSERT, UPDATE, oder DELETE Befehle und beobachten Sie die Ausgabe in Ihrer Anwendung, die auf die entsprechenden NOTIFY-Kanäle hört.



## Wichtige Kommandos und Einstellungen

* pg_notify(channel, message): Sendet eine Nachricht an einen bestimmten Kanal. Wird in den Trigger-Funktionen verwendet, um Benachrichtigungen zu senden.

* LISTEN channel_name: Abonnieren eines Kanals, um Benachrichtigungen zu empfangen.

* UNLISTEN channel_name: Beenden des Abonnements eines Kanals.

* NOTIFY channel_name, 'message': Manuelles Senden einer Nachricht an einen Kanal.



## Was die Trigger-Einstellungen bedeuten

* Zeitpunkt (AFTER): Gibt an, dass der Trigger nach der Datenänderungsoperation ausgeführt wird.

* Ereignis (INSERT OR UPDATE OR DELETE): Definiert, auf welche Datenbankoperationen der Trigger reagieren soll.

* Typ (FOR EACH ROW): Besagt, dass die Trigger-Funktion für jede geänderte Zeile einzeln aufgerufen wird.



## Zu Beachten

* Die Trigger-Funktionen müssen vor der Erstellung der Trigger definiert werden.

* Änderungen an der Trigger-Funktion (z.B. durch CREATE OR REPLACE FUNCTION) beeinflussen nicht automatisch die bereits erstellten Trigger.

* Überprüfen Sie nach einer Funktionserneuerung, ob die Trigger wie erwartet funktionieren.

* Die Benutzung von CREATE OR REPLACE FUNCTION erlaubt es, eine Funktion zu aktualisieren, ohne bestehende Abhängigkeiten zu löschen oder neu erstellen zu müssen.


Testen Sie das System gründlich in einer Entwicklungsumgebung, bevor Sie es in einer Produktionsumgebung einsetzen.
