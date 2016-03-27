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

### JavaScript Formatting:
-Naming conventions for JavaScript variables should be the same as for Python above.  
-functions should also follow the same naming conventions as Python. Also, squiggly brackets should st