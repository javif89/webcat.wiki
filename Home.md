# Welcome to the webcat wiki!
Here I will write information pertaining to the inner workings of WebCat so anyone who wants to contribute can better understand the program.

# Overview of WebCat
# Languages and Libraries
WebCat is written in python 3
## Webcat uses these libraries in order to work
* [http.server](https://docs.python.org/3/library/http.server.html)
* [subprocess](https://docs.python.org/3/library/subprocess.html) (to run LOLCODE through lci)

## Custom libraries. Found in the 'lib' folder of the installation
* Parser.py (to go through the .lol file and extract the lolcode and run it through lci)