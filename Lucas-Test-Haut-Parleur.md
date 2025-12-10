Explication : 

Image : 


Ressource : 

https://www.gotronic.fr/pj2-38027-gt0520-3116.pdf


const int ledrougepin = 26;

const int ledvertpin = 27;

setup

pinMode(ledrougepin, OUTPUT);
pinMode(ledvertpin, OUTPUT);

callback 

if (String(topic) == "esp32_master/ledrouge")
  {
    Serial.print("Changing output to ");
    if (messageTemp == "on")
    {
      Serial.println("LED Rouge on");
      digitalWrite(ledrougepin, HIGH);
    }
    else if (messageTemp == "off")
    {
      Serial.println("LED Rouge off");
      digitalWrite(ledrougepin, LOW);
    }
  }

  if (String(topic) == "esp32_master/ledvert")
  {
    Serial.print("Changing output to ");
    if (messageTemp == "on")
    {
      Serial.println("LED Vert on");
      digitalWrite(ledvertpin, HIGH);
    }
    else if (messageTemp == "off")
    {
      Serial.println("LED Vert off");
      digitalWrite(ledvertpin, LOW);
    }
  }


reconnecte 

client.subscribe("esp32_master/ledrouge");

client.subscribe("esp32_master/ledvert");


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

const int button1Pin = 25;

const int button2Pin = 13;

const int button3Pin = 5;

pinMode(button1Pin, INPUT_PULLUP);

  pinMode(button2Pin, INPUT_PULLUP);

  pinMode(button3Pin, INPUT_PULLUP);



int buttonState = digitalRead(buttonPin);
    if (buttonState == LOW)
    {
      Serial.print("Publish message: ");
      String msg = "down";
      Serial.println(msg);
      client.publish("esp32_master/button1", msg.c_str());
    }
    else
    {
      Serial.print("Publish message: ");
      String msg = "up";
      Serial.println(msg);
      client.publish("esp32_master/button1", msg.c_str());
    }