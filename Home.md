## github wiki markdown ##
https://guides.github.com/
https://www.youtube.com/githubguides
https://guides.github.com/features/mastering-markdown/#GitHub-flavored-markdown
## learn python 3.4.0 ##
https://teamtreehouse.com/tracks/learn-python
https://translate.google.fr/?hl=en#en/fr/odd%20number
## learn FLASK ##
https://teamtreehouse.com/tracks/learn-flask
### python Basics 2h ###
### python Collection 3h ###
1. **lists**
2. **slices**
https://docs.python.org/3.4/library/functions.html?highlight=slice#slice
3. **dict**

**counts.py**

Write a function named members that takes two arguments, a dictionary and a list of keys. Return a count of how many of the items in the list are also keys in the dictionary.
```python 
some_dict = {'a': 1, 'b': 2, 'c': 3}
key_list = ['a', 'b', 'd']

def members(some_dict, key_list):
  counts = 0
  for item in key_list:
    if item in some_dict.keys():
      counts += 1
  return counts
```
**word_count.py**
```python
def word_count(sentence):
    new_dict = {}
    word_list = sentence.split()
    count = 0

    for original_word in word_list:
        if original_word not in new_dict:
            count = 0
            for comparison_word in word_list:
                if original_word == comparison_word:
                    count += 1
                    new_dict.update({original_word: count})
    return new_dict
```
Unpacking a dictionary - Pulling multiple keys and their values of out of a dictionary to feed them to a function.
```python
>>> my_dict = {'name': 'Kenneth'}

>>> "Hi, my name is {name}!".format(**my_dict)

"Hi, my name is Kenneth!"
```
**string_factory.py**
```python
def string_factory(dicts, string):
    strings = []
    for items in dicts:
        strings.append(string.format(**items))
    return strings
```
### tuto ###
https://www.tutorialspoint.com/python/list_append.htm
### openclassroom ###
https://openclassrooms.com/courses/creez-vos-applications-web-avec-flask/presentation-de-flask