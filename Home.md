# AWS AI Scratch Extension Wiki

AWS AI Scratch Extension is a [Scratch](https://scratch.mit.edu/) [Extension](https://en.scratch-wiki.info/wiki/Scratch_Extension) that allows users to try [Amazon Web Services](https://aws.amazon.com/) AI Services like [Amazon Polly](https://aws.amazon.com/polly/) and [Amazon Translate](https://aws.amazon.com/translate/) for converting text to speech and translating text between different languages.

Try extension with sample project that translates from English to Spanish [here](https://scratchx.org/?url=https://ceyhunozgun.github.io/awsAIScratchExtension/englishToSpanish.sbx).

Try extension [here](https://scratchx.org/?url=https://ceyhunozgun.github.io/awsAIScratchExtension/awsAiServicesScratchExtension.js).

Find code on GitHub [repo](https://github.com/ceyhunozgun/awsAIScratchExtension)

For more information on Scratch extensions, see [here](https://scratchx.org/).

# Blocks

![Blocks for the extension](https://ceyhunozgun.github.io/awsAIScratchExtension/blocks.png)

## Generic Blocks

### init AWS [region]
Initialize AWS JavaScript SDK for connecting to the specified [AWS region](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RegionsAndAvailabilityZones.html).
This block asks AWS Access Key Id and Secret Access Key with JavaScript prompt method and remembers if it is started again without closing the browser. For more information on getting access keys, see [here](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys).
Please note that you **should keep your AWS secret keys private**, and I recommend you to apply 'Least Privileges' practice for these credentials by adding **AmazonPollyReadOnlyAccess** and **TranslateReadOnly** policies only. For more information, see [**IAM Best Practices**](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html). 

## Amazon Polly Blocks

### choose language [language]
Selects the language that will be used by Amazon Polly. Currently supported languages are English, Spanish, French, German, Italian and Turkish.

### say [text]
Converts text to speech using Amazon Polly **[synthesizeSpeech](https://docs.aws.amazon.com/polly/latest/dg/API_SynthesizeSpeech.html)** method in selected language and plays the audio file.

## Amazon Translate Blocks

### choose source language [language]
Selects the language that will be used as source language by Amazon Translate. Currently supported languages are: Currently supported languages are English, Spanish, French, German, Italian and Turkish. Please note that Amazon Translate supports the translation from English to other languages and from other languages to English only for now.

### choose target language [language]
Selects the language that will be used as the target language by Amazon Translate. 

### translate [text]
Translates the text from selected source language to selected target language using Amazon Translate [translateText](https://docs.aws.amazon.com/translate/latest/dg/API_TranslateText.html) method and sets translatedText variable.

### translatedText
Contains the translation result.

