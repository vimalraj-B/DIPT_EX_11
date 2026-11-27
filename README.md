# Ex.No:11-Implementation of Huffman Coding Algorithm
### Aim :
To implement the Huffman Coding algorithm in Python to generate variable-length binary codes based on the frequency of characters in a given input string.
### Developed By : VIMALRAJ B
### Register Number : 212224230304
### Procedure :
1. Get the input string.
2. Calculate the frequency of each character in the input string.
3. Create tree nodes for each character with its frequency.
4. Sort the nodes based on their frequencies.
5. Select the two nodes with the smallest frequencies and combine them.
6. Repeat the process until a single Huffman tree is formed.
7. Generate binary codes by traversing the Huffman tree (0 for left and 1 for right).
8. Display each character along with its corresponding Huffman code.

### Program : 
```python
# Step 1: Get the input string
input_string = "VIMALRAJ B"  # Example input string
# Step 2: Calculate frequency of each character in the input string
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1
# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]
# Step 4: Main function to implement Huffman coding
while len(nodes) > 1:
    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]
# Step 5: Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  # If it's a leaf node
        huffman_codes[tree[0]] = code
    else:  # If it's an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)
# Step 6: Print the characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")
```
### Output : 

<img width="190" height="195" alt="image" src="https://github.com/user-attachments/assets/00889933-b284-4618-8f9f-5c076bf0b612" />

### Result :
Thus, the Huffman Coding algorithm was successfully implemented using Python. The character frequencies were calculated, and unique variable-length binary codes were generated for the given input string.
