***
***

### Test case 1.0: Access text-snippet only when logged in.
Make sure you can't access the text-snippet form without logged in.

#### Input:
* Navigate to login

#### Output:
* The text "Login to leave your text-snippet on the wall!", is shown.
* No form is shown.

***
***

### Test case 1.1: Access text-snippet when logged in.
Make sure you can see how many characters left you can write on the wall, when logged in.

#### Input:
* Navigate to login
* Logged in


#### Output:
* the text "Theres room for 0-50 more letters", is shown.


***
***

### Test case 1.2: Reset the wall of text-snippets by filling in the remaining characters.
Make sure to write in the amount of remaining letters and not more or less.

#### Input:
* "Theres room for 6 more letters"

#### Output