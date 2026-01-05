A Piège code is intended to be read from start to finish, through each and every character. It’s important for an interpreter to keep track of character indices.

At any main character index, if a structure, a function, or an operator (collectively called “function” for now) is detected from that index to the index a distance equal to the length of that function away, a temporary character index is created to read the content of the function.

Certain functions allow setting the main character index to a specific location in the code or moving the index a certain distance away from those functions.

The program should end when the main character index reaches the end of the code, or when an end function is called.