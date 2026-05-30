# lithic

- A short explanation of how you found the hidden challenge

I have found it after performing the below steps (sequence is ordered):

1.- I copied the entire page and asked Gemini AI to identify any pattern.
2.- Since Gemini Ai did not find any pattern in the copied text, it recommended to look for keywords in html source (secret, code , hidden, etc.). It also recommended to check developer tool console, without luck.
3.- Using the browser tool I checked the HTTP Header without luck.
4.- Annoyed by the lack of success, I simply googled "where does lithic hides the secret code in their job application". It gave me the following tip "Crack the code... [Base64-encoded string]"
5.- At this point I knew. There has to be a base64 encoded string in the html code, which I found rather quickly.

- How you decoded the original string

I saved it to a file puzzle.txt and used:

ernesvega@Myprecious:~$ base64 -d puzzle.txt > puzzle.py

- What this script does

It decrypts the password variable and generates a hash256 value (the proof code printed) from a formatted string made from: candidate name(lowercase):decrypted answer:"so-long-and-thanks"

- The command you ran

DONT_PANIC=1 python3 puzzle.py --candidate "Ernesto Vega Barrios"

- The exact output you received

Decrypted password: 42
Candidate: Ernesto Vega Barrios
Proof code: 2caac18f959b

- The final decrypted answer

42

- Any tools you used, including AI tools

Gemini AI (fast)
Ubuntu Linux (over WSL)
Mozilla Firefox
Windows 11 Pro


