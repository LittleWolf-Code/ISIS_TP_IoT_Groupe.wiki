Explication :

Image :

Ressource : https://wiki.seeedstudio.com/Grove-GSR_Sensor/

<img width="342" height="336" alt="image" src="https://github.com/user-attachments/assets/8eb5dc6b-ad9e-4149-a30e-cbd26aa690ae" />






#include <Arduino.h>

#include <WiFi.h>
#include <PubSubClient.h>
#include <Wire.h>


// TODO : Replace the next variables with your SSID/Password combination
const char *ssid = "iot";
const char *password = "iotisis;";

// TODO : Add your MQTT Broker IP address, example:
// const char* mqtt_server = "192.168.1.144";
const char *mqtt_server = "172.18.32.43";

WiFiClient espClient;
PubSubClient client(espClient);
long lastMsg = 0;
char msg[50];
int value = 0;

void setup_wifi();
void callback(char *topic, byte *message, unsigned int length);


const int GSR = 36;  // ou A0 si ton IDE le reconnaît ainsi
int sensorValue = 0;
int gsr_average = 0;


void setup() {
  Serial.begin(115200);

  setup_wifi();
  client.setServer(mqtt_server, 1883);
  client.setCallback(callback);

  delay(1000);
  Serial.println("Test du capteur Grove GSR avec moyenne de 10 lectures");
}

void setup_wifi()
{
  delay(10);
  // We start by connecting to a WiFi network
  Serial.println();
  Serial.print("Connecting to ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED)
  {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
}

void callback(char *topic, byte *message, unsigned int length)
{
  Serial.print("Message arrived on topic: ");
  Serial.print(topic);
  Serial.print(". Message: ");
  String messageTemp;

  for (int i = 0; i < length; i++)
  {
    Serial.print((char)message[i]);
    messageTemp += (char)message[i];
  }
  Serial.println();
}

void reconnect()
{
  // Loop until we're reconnected
  while (!client.connected())
  {
    Serial.print("Attempting MQTT connection...");
    // Attempt to connect
    if (client.connect("ESP32Client_GSR"))
    {
      Serial.println("connected");
    }
    else
    {
      Serial.print("failed, rc=");
      Serial.print(client.state());
      Serial.println(" try again in 5 seconds");
      // Wait 5 seconds before retrying
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  client.loop();  // important pour garder la connexion MQTT active

  // Moyenne de 10 mesures pour lisser les valeurs
  long sum = 0;
  for (int i = 0; i < 10; i++) {
    sensorValue = analogRead(GSR);
    sum += sensorValue;
    delay(5);
  }

  gsr_average = sum / 10;
  Serial.print("Valeur GSR moyenne : ");
  Serial.println(gsr_average);

  // Publier sur MQTT toutes les 200 ms
  snprintf(msg, sizeof(msg), "%d", gsr_average);
  client.publish("esp32/gsr", msg);

  delay(200);
}






