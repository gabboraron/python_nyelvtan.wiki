A [dict.py](https://github.com/gabboraron/python_nyelvtan/blob/master/dictionary/dict.py) egy szótárban, a ([data.json](https://github.com/gabboraron/python_nyelvtan/blob/master/dictionary/data.json)-ben) keres a megadott kifejezésekre.

Érdekes részek, a keresett kifejezéshez hasonló keresése a `from difflib import get_close_matches`-el:
````Python
 closematches = get_close_matches(word,data.keys())
````