### Download
[https://github.com/hss241/TransThunder/releases/download/v3.3.0/TransThunder.exe](https://github.com/hss241/TransThunder/releases/download/v3.3.0/TransThunder.exe)
### How to use ( English )  
1. Start TransThunder.exe
2. Write the target language in the transthunder.ini's lang, which is generated in the same directory ( If you want to translate other languages to Japanese, change en to ja )
3. Restart after changing the target language
4. The chat in combat is translated and comes out on the console!
---

### Beep when you receive a chat with or without a translation
1. Rewrite transthunder.ini's beep to True

### You can view the translation results in your browser ( Even on your smartphone )
1. Rewrite transthunder.ini's browse to True
2. Write the port number in the transthunder.ini's flask and websocket ( Usually no problem without rewriting )
3. Write an IP address in the transthunder.ini's host ( Only access to this IP address is allowed )
4. Enter the IP address and port number of the PC on which this software is running into your browser  
    Example ) http://localhost:10101/
5. It shows up just like the console!

### DeepL translation
- Setting deepl to True in transthunder.ini will result in DeepL translation
  - You need to install Firefox (79.0) or Chrome (84.0.4147.30) or above version
    - Firefox takes precedence
    - Unsupported languages will still be translated as before

### Translated
- Other languages

### Not translated
- Target language