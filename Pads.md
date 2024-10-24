# Pads
![pad_module](https://github.com/user-attachments/assets/0ed4bdae-87fd-4c03-a42d-6cb16860c3b1)

# Idea
The pads are the heart of our project. They are able to detect if somebody is present on the pad, and alert players with sounds emitted from the piezo buzzers.

# How it works
The tech in the Pads powered by a 3000mAh LiPo battery, which connects to the microcontroller, an ESP8266 D1 R2. It does simple tasks like transmitting the readings from the weight sensors to the Main Module via ESP-NOW or waiting until a player is present on the pad. The orchestration of multiple pads happens on the Main Module.