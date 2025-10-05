In  C like most languages the comments are used to ignore the stuff inside those comment blocks. wont be executed or complied

mainly two types of comments are there in c. 
	A. Single line comments.
	B. Multi line comments.

### Single line comment

only comments one line 

syntax
`// this is a single line comment`

### Multi line comment

comments multiple lines

syntax
`/*`  
`* this will comment out the stuff in this line as well as the next line`
 `* it will comment out the lines until  the end of  "*/"` 
 `*/`


Apart from these 3 comments we can use one more way for commenting which is mostly being used for documentation purpose so that in c doxygen can analyse the complete c files and extract the documentation from the specially formatted comments.

syntax

`/*!` 
`* this is an example for documented comments`
`* @brief some one line description`
`* @return what the function returns`
`* @author dr_atomic`
`*/`

doxygen also supports doxygen tags like @Params ,@Author, etc. using these tags will help doxygen to extract information from specially formatted comments (uses tags) and generate comprehensive documentation in different formats like pdfs, latex, html and more. 