# Design Document

The application opens a new window which prompts the user to choose a text file.

## Environment
The implementation is done using Python 3. tkinter and ttkthemes libraries are used for GUI. For plotting histogram matplotlib module of Python is used.

## Design
When the "Choose datafile..." button is pressed, a new frame opens which displays all the files and directories on your computer to choose from. 

After a file is chosen, the user can perform the following four operations on the file:
* Show Datafile: Displays the contents of the chosen text file.
* Show Stats: Displays the statistics of the file which includes the line, word, and character stats, the longest word in the file, and the frequencies of 10 most commonly occurring words. This is done by looping through each line of file, splitting it and counting number of words and lines. 
* Show Histogram: Displays a histogram of the words in the file corresponding to their frequencies. This is done by looping through each word of the file and maintaining a dictionary with key as the word and value as the frequency of the word. Finally a histogram is plotted using matplotlib module.
* Refresh: Reloads the chosen file to include any updates that have been made to it. To reload, current window is destroyed to open up new refreshed or updated window.

After datafile is chosen, when the "Choose keyword file..." button is pressed, a new frame opens which displays all the files and directories on your computer to choose from.

After a keyword file is chosen, the user can perform the following operations:
> to split the text(datafile) into sentences, 'nltk' library is used.
* Show keyword file: Display all the keywords of the chosen keyword file. This is done by looping through each keyword in the keyword file.
* Show keyword lines: Display all the sentences from the chosen datafile which contains at least one keyword. From nltk library, sent_tokenize module is used to split the datafile into sentences. For each sentence, it is further splitted into words and a counter is used to count the number of keywords in a sentence by looping through each word in a sentence. For each sentence, if counter gets non zero value then sentence is displayed.

_The words present in file ignoredWords.txt are ignored during processing of file._
 