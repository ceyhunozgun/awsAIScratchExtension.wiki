This project uses AWS AI Scratch Extension for converting text to speech in English and translating text from English to Spanish.

You can try the project [here](https://scratchx.org/?url=https://ceyhunozgun.github.io/awsAIScratchExtension/englishToSpanish.sbx).

When you click the link, ScratchX will give you a warning like below, click 'I understand, continue' to load the project.

![](https://ceyhunozgun.github.io/awsAIScratchExtension/warning.png)

When the project is loaded, it will look like below.

![](https://ceyhunozgun.github.io/awsAIScratchExtension/sample.png)

The project contains 3 parts.

First part initializes AWS services and plays a welcome message using **say** block.

![Initialization part](https://ceyhunozgun.github.io/awsAIScratchExtension/part1.png)

Second part runs when 's' key is pressed. When 's' key pressed, the user is requested to enter a sentence and sentence is read using **say** block.

![](https://ceyhunozgun.github.io/awsAIScratchExtension/part2.png)

When 't' key pressed, third part prepares Amazon Translate calls by selecting English as source language and Spanish as target language. After that, the user is requsted to enter a sentence in English and then sentence is translated to Spanish using **translate** block and read in Spanish using **say** block

![](https://ceyhunozgun.github.io/awsAIScratchExtension/part3.png)
