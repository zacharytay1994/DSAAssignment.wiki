**Welcome to the DSAAssignment wiki!**

Using a Trie data structure to implement basic dictionary search functions.

## What makes up a Trie Node
1. A boolean value `isLeaf` which is set to true if Node is an end of a word in the dictionary.

2. An array of size 128 'Trie* character[128]' which will hold addresses of other Trie Nodes. An array of pointers basically.

If you think of a Trie data structure as a tree, each element in the tree represents a character, and each character is a Trie Node.

An Example of a tree with words "this is a trie" inserted:
[[https://github.com/zacharytay1994/DSAAssignment/blob/master/exampletree.jpg]]
From the image above, you can see why the character[] array in each Trie Node has to have a size of 128, because it emulates the characters in ASCII numbers. If a character is initiated it will be stored in its corresponding ASCII index. If a character index is not initiated, it will be nullptr as you will see in the insert() function.

This is the basis of using a Trie, if you understand this you will probably know how to implement the following functions with appropriate pointer, recursion knowledge.
## Trie()
**Set isLeaf to false**
```
this->isLeaf = false;
```
**Set all array element's address to nullptr**
```
for (int i = 0; i < CHAR_SIZE; i++)
{
	this->character[i] = nullptr;
}
```
'this' is a pointer that points to the object's address.
## insert()
Inserts word into a .txt document.

**Pseudocode**
```
// 1. Get root node
// 2. Check if root character[] array has first character in word
// 3. If not, initiate ASCII index with new Trie.
// 4. Traverse to index
// 5. Loop for now character[] array with next character in word
```
**Code**
```
void Trie::insert(const string key)
{
	Trie* current = this;
	for (int i = 0; i < key.length(); i++)
	{
		if (current->character[key[i]] == nullptr)
		{
			current->character[key[i]] = new Trie();
		}
		current = current->character[key[i]];
	}
	current->isLeaf = true;
}
```
## search()
Input word search return true if found, false if not found.

**Pseudocode:**
```
// 1. Check if tree is empty
// 2. Get root node
// 3. Check if first character in word is initiated in character[] array
// 4. If yes, Traverse to next node and loop 
// 5. If no, return false
// 6. After for loop, return isLeaf of node, if inserted correctly it should return true
```
**Code**
```
const bool Trie::search(const string key)
{
	if (this == nullptr)
	{
		return false;
	}
	Trie* current = this;
	for (int i = 0; i < key.length(); i++)
	{
		current = current->character[key[i]];
		if (current == nullptr)
		{
			return false;
		}
	}
	return current->isLeaf;
}
```
## traverse(string&, Trie*)
A recursive function to get all words under that Node. Used in the searchNearest() function.

**Pseudocode**
```
// 1. Loop through entire character[] array
// 2. Check if at index is not nullptr
// 3. If not, create `temp` pointer to point at character[] index
// 4. Convert from ASCII number to character
// 5. Create `tempString` which is string& + ASCIIchar
// 6. Check if Node is leaf
// 7. If yes, `traverse(tempString, temp)`
// 8. If not, print out `tempString`
```
**Code**
```
void Trie::traverse(string& prefix, Trie* trie)
{
	for (int i = 0; i < CHAR_SIZE; i++)
	{
		if (trie->character[i] != nullptr)
		{
			Trie* temp = trie->character[i];
			char asciiChar = char(i);
			string tempString = prefix + asciiChar;
			if (!temp->isLeaf)
			{
				traverse(tempString, temp);
			}
			else
			{
				cout << tempString << endl;
			}
		}
	}
}
```
Note: Since one branch can have multiple paths, we use the reference to the string to append characters to the root string that it is referencing. And we use the tempString that we created, as a new root string for the different paths opened as the recursion executes. Do not confuse `string& prefix` with `string tempString`.
## searchClosest()
Gets input string, returns all words that have prefix matching string in dictionary.

**Pseudocode**
```
// 1. 
```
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
