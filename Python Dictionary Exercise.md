# Python Dictionary Exercise

## 1. Creating and Accessing Dictionary

### 1a) Create a dictionary of 10 elements
```python
my_dict = {
    "Name": "Sarah",
    "Age": 26,
    "Gender": "Female",
    "City": "New Jersey",
    "Country": "USA",
    "Email": "sarah@example.com",
    "Phone": "123-456-7890",
    "Occupation": "Doctor",
    "Salary": 85000,
    "Married": False
}
print("Dictionary of 10 elements:", my_dict)
```
### 1b) Take user input to create a dictionary
```python
my_user_dict = {}
while True:
    ssn = input("SSN: ")
    name = input("Name: ")
    my_user_dict[ssn] = name
    cont = input("Do you want to continue (Y/N)? ")
    if cont.upper() != 'Y':
        break
print("User Dictionary:", my_user_dict)
```
### 1c) Check for valid key & value pairs and key duplication
```python
tuples_list = [
    ('Name', 'Sarah Connor'),
    ('Date of birth', '1 Jan 1980'),
    ('Address', ('1000 Black Mountain Drive', 92126)),
    ('Name', 'Jim Hawkins')
]
dict_from_tuples = {}
for item in tuples_list:
    key = item[0]
    value = item[1]
    while key in dict_from_tuples:
        print(f"Duplicate key found: {key}")
        key = input("Please enter a new key: ")
    dict_from_tuples[key] = value
print("Dictionary after checking duplicates:", dict_from_tuples)
```
### 1d) Convert list into a dictionary using loop
```python
list_data = [
    ('Python', 3.11),
    ('Java', 17),
    ('C++', 20),
    ('JavaScript', 2023)
]

dict_from_list = {}
for pair in list_data:
    dict_from_list[pair[0]] = pair[1]
print("Dictionary from list:", dict_from_list)
```
### 1e) Count words in a text using dictionary
```python
text = """The tiger (Panthera tigris) is a large cat and a member of the genus Panthera native to Asia. It has a powerful, muscular body with a large head and paws, a long tail and orange fur with black, mostly vertical stripes. It is traditionally classified into nine recent subspecies, though some recognise only two subspecies, mainland Asian tigers and the island tigers of the Sunda Islands."""
word_count = {}
words = text.split()
for word in words:
    word = word.strip(".,()").lower()
    if word in word_count:
        word_count[word] += 1
    else:
        word_count[word] = 1
print("Word count dictionary:", word_count)
```
# 2. Troubleshooting
### 2a) Change the content of d_copy without affecting d_orig
```python

import copy
d_orig = {123: "Coconut"}
d_copy = copy.deepcopy(d_orig)  # independent copy

# Modify the copy
d_copy[123] = "Mango"
d_copy[456] = "Banana"

# Verify
print("Original dictionary:", d_orig)
print("Copied dictionary:", d_copy)
```
### 2b) Proposal if modifying copy affects original
```python
# If we had done:
# d_copy = d_orig
# Then modifying d_copy would also change d_orig because both point to the same dictionary.

# Solution: use copy.deepcopy() (or d_copy = d_orig.copy() for a shallow copy)
# to create an independent dictionary, so changes to d_copy do NOT affect d_orig.
```
### 2c) Generate TypeError: unhashable type: 'list'
```python
d_error = {}
my_list = [1, 2, 3]

try:
    d_error[my_list] = "Test"  # ❌ Raises TypeError
except TypeError as e:
    print("Error generated:", e)

# Explanation:
# Dictionary keys must be immutable (like str, int, or tuple).
# Lists are mutable, so they cannot be used as keys.
```
# Challenges
-Dealing with duplicate keys in tuples meant that user input was necessary to break a tie.

-Knowing the difference between reference copy and deepcopy for dictionaries.

-Counting words in a text had to account for word boundaries despite punctuation.

-Preventing TypeError for mutable types as dict keys.












