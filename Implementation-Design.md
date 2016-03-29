# Implementation Design

This document is to serve as a guide to properly format the code that will be written throughout the project. 

### Python (Django) Formatting:
-All variable assignments and logical loops should be followed by a new line. For example:  

    var num = 1
    var numAgain = 2
    if i == 3:
        num = 3
  
-All logical structures followed by a colon (:) should be proceeded by a new line followed by a single indentation.  
-Variable names should start with a lowercase letter with each letter of a new word being capitol as well. Or the variables can be named where each new word is followed by an underscore (_). For example:  

    numOne = 1
    num_two = 2

-When commenting in Python use # for single line comments and triple double quotes ("""Comment here""") for multi-line comments and documentation. For example:  

    #I'm a single line comment.  
    
    """
    I am a multi-line comment.  
    """

-All Documentation Comments will be like this:

    def myFunction():
        """
        Document function parameters , return values ,what it does
        etc.
        """

### HTML Formatting:
-All tags should be inline and proceeded after one another. The only exceptions to this are p tags, span tags, short div tags, a tags, input tags, and button tags. The best advice is to use your discretion when determining whether to keep HTML tags in line or to put a new line between them. For example: 
 
    <p>This can be one line because it is short</p>
    <div>
    I am going to make this multiple lines because this is going to be very long and will probably put multiple other
    HTML tags in this div tag.
    </div>  

-*Another tip is to indent on each new line under a HTML tag. If you have multiple HTML tags under another HTML tag indent! This improves readability. For example:  

    <div>
        <div>
            <span></span>
        </div>
    </div>

-When commenting HTML use <!-- I'm a comment -->

### JavaScript Formatting:
-Naming conventions for JavaScript variables should be the same as for Python above.    
-functions should also follow the same naming conventions as Python. Also, squiggly brackets should start right after the closing parentheses or on the next line. With the closing parentheses following after on a new line. For example:  
    
    function myFunction(){  
        var num = 1;
    }
    
    //Or
    
    function myFunction()  
    {
        var num = 1;
    }  

-A new line should be entered after each semicolon.  
-When commenting in JavaScript use // for single line comments. Use /\* \*/ For multi-line comments. Use /\*\* \*\*/ For documentation. For example:  

    //I'm just on one line.  
    
    /*I'm on two lines
    * see?  
    */  
     
    /**
    * I'm documentation (Description of what function/page does).
    *  
    * @author Your first and last name (Don't use for documenting functions).
    * @team name of team (Don't use for documenting functions).
    * @date date you created this document (Don't use this for documenting functions--only the page).
    * @param {Data Type} any parameters for the function explaining what they are and used for (This is for functions).
    */
    
**When documenting a file include the following after your description:**  
-@author is the person who wrote the code.  
-@team is the name of the team (For us it would Web Development).
-@date the date the file was created.  
  
**When documenting functions include the following after your descriptions:**  
-@param {Data Type} and parameters for the function explaining what they are and used for.  
-@return use this only if you are returning a data type from a function. Simply explain what you are returning.
