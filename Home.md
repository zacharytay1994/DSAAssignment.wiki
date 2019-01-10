**Welcome to the DSAAssignment wiki!**

Using a Trie data structure to dictionary search functions.

## What makes up a Trie Node
1. A boolean value which is set to true if Node is an end of a word in the dictionary.
```
isLeaf = false;
```
2. An array of size 128 which will hold addresses of other Trie Nodes. An array of pointers basically.
```
Trie* character[CHAR_SIZE];
```
If you think of a Trie data structure as a tree, each element in the tree represents a character, and each character is a Trie Node.

An Example of a tree with words "this is a trie"
[[https://github.com/zacharytay1994/DSAAssignment/blob/master/exampletree.jpg]]



**Functions implemented here:**

## search()
Input word search return true if found, false if not found.
**Pseudocode**

// Suggest words based on prefix input
- searchClosest()

// Checks a word, return true if insertion error detected, suggest word, false if not
- searchErrorInsertion(string)

// Checks a word, return true if deletion error detected, suggest word, false if not
- searchErrorDeletion(string)

// Checks a word, return true if substitution error detected, suggest word, false if not
- searchErrorSubstitution(string)

// Checks a word, return true if transposition error detected, suggest word, false if not
- searchErrorTransposition(string)

~ explanation ~
~ coming soon ~
