**Welcome to the DSAAssignment wiki!**

Using a Trie data structure to implement basic dictionary search functions.

## What makes up a Trie Node
1. A boolean value `isLeaf` which is set to true if Node is an end of a word in the dictionary.

2. An array of size 128 `Trie* character[128]` which will hold addresses of other Trie Nodes. An array of pointers basically.

If you think of a Trie data structure as a tree, each element in the tree represents a character, and each character is a Trie Node.

An Example of a tree with words "this is a trie" inserted:
[[https://github.com/zacharytay1994/DSAAssignment/blob/master/exampletree.jpg]]
From the image above, you can see why the character[] array in each Trie Node has to have a size of 128, because it emulates the characters in ASCII numbers. If a character is initiated it will be stored in its corresponding ASCII index. If a character index is not initiated, it will be nullptr as you will see in the Trie() constructor.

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
## How to initiate a .txt file into the data structure?
Simply run a for loop through the txt file for each word read, and call an insert() on them.
```
Trie trieDict = new Trie;
ifstream readText;
readText.open("dictionary.txt");
string x;
while (readText >> x)
{
   trieDict.insert(x);
}
readText.close();
```
## insert()
Inserts word into a root Trie Node (dictionary data structure).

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
**Step by Step Explanation**

If you require a step by step explanation of what the above code does. You might have to zoom in.
[[https://github.com/zacharytay1994/DSAAssignment/blob/master/exampletree2.jpg]]
## search()
Input word search return true if found, false if not found.

**Pseudocode**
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
**Step by Step Explanation**
[[https://github.com/zacharytay1994/DSAAssignment/blob/master/exampletree3.jpg]]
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
void Trie::traverse(string prefix, Trie* trie)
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
**Step by Step Explanation**
[[https://github.com/zacharytay1994/DSAAssignment/blob/master/exampletree4.jpg]]
Note: Since one branch can have multiple paths, we use the tempString that we created, as a new root string for the different paths opened as the recursion executes. Do not confuse `string prefix` with `string tempString`.
## searchClosest()
Gets input string, traverse to last prefix character, calls traverse() function to return all words that have prefix matching string in dictionary.

Most of the heavy lifting has already been done by traverse(). This function just does all the basic node checks, and passes the node of the last character in string and passes it to traverse().

**Pseudocode**
```
// 1. Check if prefix already is a word, return word is yes
// 2. Check if dictionary is empty
// 3. Get root address
// 4. Traverse to next character
// 5. Check if null, if no, loop, if yes, prefix doesn't exist
// 6. If reached last character in prefix, call traverse()
```
**Code**
```
const void Trie::searchClosest(Trie* trie, string prefix)
{
	bool check = true;
	if (trie->search(prefix))
	{
		cout << prefix << endl;
	}
	if (this == nullptr)
	{
		cout << "There is nothing in this damn text file." << endl;
	}
	else
	{
		Trie* current = this;
		for (int i = 0; i < prefix.length(); i++)
		{
			if (current->character[prefix[i]] == nullptr)
			{
				cout << "No such word with prefix found." << endl;
				check = false;
				break;	
			}
			else
			{
				current = current->character[prefix[i]];
			}	
		}
		if (check)
		{
			traverse(prefix, current);
		}	
	}
}
```
# Different Error Checks
Below are some of the error checks you can implement with the basic functions above. Mainly using the search() function and a few loops, we will be able to determine what kind of error it is and what the intended word should/could have been.
## searchErrorInsertion()
Checks a word, return true if insertion error detected, suggest word, false if not.

**For Example**

Assuming word "distance" exists in your dictionary:

1. ditstance -> distance, an extra t is present, returning distance.

Assuming word "store" and "story" exists in your dictionary:

2. storey -> store/story, an extra e or y is present depending on which word is desired, returning store and story.
## searchErrorDeletion()
Checks a word, return true if deletion error detected, suggest word, false if not

**For Example**

Assuming word "distance" exists in your dictionary:

1. ditance -> distance, an s is missing, returning distance.

Assuming word "store" and "story" exists in your dictionary:

2. stor -> store/story, an e or y is missing depending on which word is desired, returning store and story.
## searchErrorSubstitution()
Checks a word, return true if substitution error detected, suggest word, false if not

**For Example**

Assuming word "distance" exists in your dictionary:

1. dirtance -> distance, an r is in place of s, returning distance.

Assuming word "start" and "story" exists in your dictionary:

2. stort -> start/story, either an o is in place of a or a t is in place of y, returning start and story.
## searchErrorTransposition()
Checks a word, return true if transposition error detected, suggest word, false if not

**For Example**

Assuming word "distance" exists in your dictionary:

1. ditsance -> distance, s and t have their positions swapped, returning distance.

Assuming words "ape" and "pea" exists in your dictionary:
2. pae -> ape/pea, either p and a are swapped or a and e are swapped, returning ape or pea.

## Explanation
As these implementations do not pertain to data structure manipulation, it should be simple enough to implement with basic logic. Refer to [trie.cpp](https://github.com/zacharytay1994/DSAAssignment/blob/master/DSAAssignment/trie.cpp) for the code!

# Little Disclaimer
I am not proficient in c++ nor data structures and algorithms as I am still learning myself, if you spot a mistake in my explanation or see code that can be improved, feel free to leave a pull request and i'll gladly make the changes! Thank you for reading!
