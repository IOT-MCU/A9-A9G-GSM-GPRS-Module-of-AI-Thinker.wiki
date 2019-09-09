Welcome to the A9-A9G-GSM-GPRS-Module-of-AI-Thinker wiki!
# MQTT AT command of A9/A9G
1. Overview of AT commands for MQTT<br>
   Command                      Description<br>
AT+MQTTCONN              Send MQTT connection packet<br>
AT+MQTTSUB               Send MQTT subscribe packet<br>
AT+MQTTPUB               Send MQTT publish packet<br>
AT+MQTTDISCONN           Disconnect MQTT<br>
2. Detailed Descriptions of AT Commands<br>
2.1 AT+MQTTCONN       Send MQTT connection packet<br>
AT+MQTTCONN=<host>,<port>,<clientid>,<aliveSeconds>,<cleansession>,<username>,<password><br>
Response:<br>
success                 OK<br>
failure                 +CME ERROR:<err><br>
Parameters:<br>     
<host>                   MQTT server name or server IP address<br>                
<port>                   MQTT server port<br>
<clientid>               Client ID, should be unique<br>
<aliveSeconds>      Keep alive interval<br>
<cleansession>      Cean session, can be 0 or 1<br>
<username>          User name (option)<br>
<password>          Password (option)<br>
Example:<br>
1.Not enter username and password<br>
AT+MQTTCONN="www.mqtt-dashboard.com",1883,"12345",120,0<br>
OK<br>
2. Enter username and password<br>
AT+MQTTCONN="www.mqtt-dashboard.com",1883,"12345",120,0,"Ai-thinker","123456"<br>
OK<br>
2.2 AT+MQTTSUB               Send MQTT subscribe packet<br>