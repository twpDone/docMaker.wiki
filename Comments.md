In order to work docMaker search for a block of comments corresponding to the following syntax:  

The block of comments start with a "##" line and ends with a "#" line.  
The lines between can be made of @keywords or plain text and must start with "#> ".  
You can have as many lines between the start line "##" and the end line "#".

    ##
    #> Some text
    #> @keyword
    #> Some text
    #

You can now have blank lines in the comment block.  

    ##
    #> Some Text
    #>
    #> @keyword
    #
  
  