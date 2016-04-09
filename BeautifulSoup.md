# BeautifulSoup

[BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/) is a python library that makes parsing HTML and XML documents much easier. To get started, you need to install the library and a HTML/XML parser. Python comes with a standard HTML parser, so you're good. Just run...

    pip install beautifulsoup4

If you need an xml parser, 
    
    pip install lxml

## Using the library

Okay, so let's say we want to scrape [CNN](https://cnn.com). Here's what we can do: first, we make a GET [request](http://docs.python-requests.org/en/master/) to CNN's home page and fetch the content. Then, we create a BeautifulSoup object, passing in the content and the parser we'll be using. This is shown below:

```python
import requests
from bs4 import BeautifulSoup

root = "http://cnn.com"
home_page = requests.get(root).content

soup = BeautifulSoup(home_page, 'html.parser')

```

### BeautifulSoup

Each BeautifulSoup object represents an entire document that you can traverse.

```python
>>> type(soup)
bs4.BeautifulSoup
>>> soup.name
'[document]'
>>>
```
### Tags

A __Tag__ object is exactly that: a tag in the document tree. A tag has a name, attributes (which you can manipulate like any python dictionary), and content (the stuff between tags).

### NavigableString

This is the bit of text within a tag.



