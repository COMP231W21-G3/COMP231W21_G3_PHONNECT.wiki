This is the Voice Command documentation for Phonnect.

- [Overview](#overview)
- [Global GUI Icon](#global-gui-icon)
- [Instructions](#instructions)
- [Response Feedback](#response-feedback)
- [Limitations](#limitations)
- [Voice Command Architecture and Design](#voice-command-architecture-and-design)
  * [Basic Flow Diagram](#basic-flow-diagram)
  * [Process Flow](#process-flow)
    + [1. Parse the speech input](#1-parse-the-speech-input)
    + [2. Mapping the keywords](#2-mapping-the-keywords)
    + [3. Mapping the function](#3-mapping-the-function)


## Overview
* Phonnect's Voice Command utilizes MDN API
* Speech Recognition refers to the speech-to-text API used to translate inputs from the microphone
* Speech Synthesizer refers to the text-to-speech API used to translate text strings into verbal words outputted by the computer speakers

## Global GUI Icon
![image](https://user-images.githubusercontent.com/25669449/112735434-4a1ce600-8f22-11eb-9399-43ca485bbf8e.png)

## Instructions
1. To begin listening for voice inputs, click the "Microphone" icon and press "Start Microphone" button
2. Once there is significant pause in speaking, the voice input will close and translate into text
3. If the input maps to a recognizable function, then it will execute, otherwise it will respond with a failure to recognize text

## Response Feedback
Once an input is received, Phonnect will process and use speech synthesizer to respond back to user.

The response is dependent on how closely the input matches the mappings. For example, if the word "post" was detected, but the action was not, then the suggestion would be "Create a content post". This can be seen in speechmapping.xml.

If the input is completely unrecognizable, the user will hear "I'm sorry, I do not recognize that command".

## Limitations
* Currently Phonnect voice command is supported on Google Chrome Browser
* The speech-to-text/text-to-speech API being used (https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) is currently limited to a few browsers
* As this is a free api, its capabilities and voice recognition are less capable than SAAS APIs such as Dragon Anywhere or Google
    * Accents may cause difficulties in recognizing inputs

## Voice Command Architecture and Design
### Basic Flow Diagram
![image](https://user-images.githubusercontent.com/25669449/111914989-9eb7f100-8a4a-11eb-81ef-f65b1c5f91f8.png)

Phonnect uses [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) offered by MDN Web Docs 

**SpeechParser** is a customized function that takes an input from the speech recognition and parses it into words and does the mapping for keywords 

**SpeechFunction** is a customized function that takes the keyword mappings to determine what the executable function should be or it will determine the response to provide if the executable function cannot be determined 

Phonnect's voice command is designed with the assumption that the natural language processing (for English) at its most basic form (sentence) is formed with a verb and a noun. We will refer to verb as "action" and noun as "object". 

For example, the sentence "I want to **go** to my **profile**" will recognize that "go" and "profile" are the last action and object registered keywords in our [speechmapping.xml](https://github.com/COMP231W21-G3/COMP231W21_G3_PHONNECT/blob/main/server/client/public/mappings/speechmapping.xml).

The voice command processing is broken down into 3 main processes after receiving the speech input:
### Process Flow
![image](https://user-images.githubusercontent.com/25669449/111916076-9d3cf780-8a4f-11eb-8510-b388417c9006.png)

#### 1. Parse the speech input
The first process after a speech input is received is to break the sentence into words in order to evaluate whether a key word exists.

#### 2. Mapping the keywords
The second process is to determine whether the key words that are "meaningful" and exists in speechmapping.xml.

#### 3. Mapping the function
If an "action" and "object" keyword is found, then the 3rd process will be to map those 2 keywords to a function and execute that function.
