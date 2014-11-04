# Comments

***

In order to work docMaker search for a block of comments corresponding to the following syntax:  

The block of comments start with a "##" line and ends with a "#" line.  
The lines between can be made of @keywords or plain text.  
You can have as many lines between the start line "##" and the end line "#".

    ##
    # Some text
    # @keyword
    # Some text
    #

Badly a block comment like:

    ##
    # Some Text
    #
    # @keyword
    #

Will cause the program to consider the end of the comments block at the first line containing a lonely '#'.  
So the comments block here ends line 3 instead of line 5.  
To avoid this you can use "# ." since the regex I use as _endline_ is : "^#[ \s]*$"  

    ##
    # Some Text
    # .
    # @keyword
    #
  
Note : \s correspond to any space char. (See man regex)  
  