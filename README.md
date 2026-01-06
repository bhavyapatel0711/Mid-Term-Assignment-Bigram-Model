Assignment Purpose

The purpose of this project is to

- Create a Language Model at the Character Level
- Select the next character predicted based solely upon the current character
- View the nature of results created when the context of data is extremely limited and examples of "garbage" or "bad English" string outputs.

The implementation is based solely on the video by Andrej Karpathy called "Let’s Build GPT From Scratch!" and ends at the 42:13 mark.

Data Set to Train the Model:

The model is trained using an uncomplicated text file named input.txt.
The input text data is composed of simple English language characters and contains pure text.
Any single character (including letters, spaces, and punctuation symbols) is considered its own token.
Because this input data is so simple, a person can easily see how each character relates to another character based on appearance patterns between consecutive characters.
The data set is be obtained from the tinyshakespeare data set as suggested.

How The Bigram Character-Level Model Is Implemented

The Bigram model works on the character-level and not at the word level.

It follows a series of steps.
- Character Extraction:
-  Identify the unique characters in the data set
-  Create a unique, numerical index for each character

Bigram Assumption
- Each character is analyzed individually as opposed to the entire sequence.
- The prediction for the next character is based upon the current character.
- There is no retention or memory of previous characters that influence the prediction.

- Embedding Table
- Each character has its own embedding table from which it learns the probability of predicting the next character.

Text Generation
- The generation process begins with the selection of a single character.
- Each subsequent character is selected probabilistically based on the current character.
- As this process continues to create longer text sequences, the resulting characters appear to be randomly generated without proper cohesion or grammar; therefore, they seem to be "broken."

This Repo Has 3 files
- biagram.py it is the code and which is the training of model and other things
- input.txt it is the data set for model training
- screenshot.jpg it is the screenshot of gibberish text shown as outputs
 
