## github wiki markdown ##
https://guides.github.com/
https://www.youtube.com/githubguides
https://guides.github.com/features/mastering-markdown/#GitHub-flavored-markdown
## learn python 3.4.0 ##
https://teamtreehouse.com/tracks/learn-python

http://legacy.python.org/dev/peps/pep-0008/

[exos de Gerard Swinnen : Apprendre Python] https://github.com/i-me/Python2014

[exos de Gerard Swinnen : Apprendre Python 3.5] https://github.com/entwanne/apprendre_python_swinnen

[Google Translate] https://translate.google.fr/?hl=en#en/fr/odd%20number
## learn FLASK ##
https://teamtreehouse.com/tracks/learn-flask
### python Basics 2h ###
### python Collection 3h ###
#####**lists**#####
#####**slices**#####
https://docs.python.org/3.4/library/functions.html?highlight=slice#slice
#####**dict**#####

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
**teachers.py**
```python
# The dictionary will be something like:
# {'Jason Seifer': ['Ruby Foundations', 'Ruby on Rails Forms', 'Technology Foundations'],
#  'Kenneth Love': ['Python Basics', 'Python Collections']}
#
# Often, it's a good idea to hold onto a max_count variable.
# Update it when you find a teacher with more classes than
# the current count. Better hold onto the teacher name somewhere
# too!
#
# Your code goes below here.

def most_classes(teacherdict):
  newdict = {}
  for key, value in teacherdict.items():
      newdict[ len(value) ] = key
  return newdict[ max(newdict.keys()) ]

def num_teachers(teacherdict):
  return len(teacherdict)

def stats(teachers):
  num_classes = []
  for name, value in teachers.items():
    new_list = [name, len(value)]
    num_classes.append(new_list)
  return num_classes

def courses(teachers):
  total_courses = []
  end_result = []
  for key in teachers.items():
    total_courses.append(teachers.values())
  for courses_of_one_teacher in teachers.values():
    for course in courses_of_one_teacher:
      end_result.append(course)
  return end_result
```
#####**Assignement**#####
### tuto ###
https://www.tutorialspoint.com/python/list_append.htm
### openclassroom ###
https://openclassrooms.com/courses/creez-vos-applications-web-avec-flask/presentation-de-flask