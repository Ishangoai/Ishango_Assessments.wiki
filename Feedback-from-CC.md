### Tip13
design the pattern of the code in plantuml/mermaid first, and then code it up

### Tip1 
add versions `>=` (never equal) on the config files to avoid dependencies conflict. Good to have flexibility.

### Tip3
create sqlalchemy engine: disconnect !!!!! (Super big error currently)
CC created a class that can do that (implements open and closed methods)

### Tip2
named tuple for DB schema, call on the enum schema, pass/call it as_dict when needed. Create single object. Everything inside enumerators has to be immutable. 



### Tip7
try using the docker composer instead of docker.
Figure out why we failed at the time and resorted to docker only

### Tip8
check why the crontab file and the entrypoint.sh exist
Although it works, Christoph says it is very incorrect and we should find out the correct way

### Tip9
Break down the GoogleSheets class into multiple ones
One object should serve 1 and only 1 purpose

### Tip10
Convert all Free Text into class variables at the start of each class before the init method
He put some examples in the files

### Tip11
type-hinting. They way we're doing it is incompatible with 3.7. 
rather import from Typing. 

### Tip12
import modules. Don't do `import as T`, `import as D`

### Tip6
for the logging, use the logger suggested by Christophe
Log everything, separate between debugger (more detail) and standard logs (operational parameters)
(I lost this information as Google meet chats don't persist when the window is closed)
(I will ask him again if he hasn't deleted the file)

### Tip4
for the decorator, wrap the orchestrator function/object with a decorator that sends an email if it fails
Create the decorator as a class (more flexible)
Production code shouldn't have debug code.

### Tip5
for the @property, this e.g. allows to set rules before updating an attribute of the object (e.g. email string verification, if the connection is still open (very useful in our case for both the requests.session as for the SQLAlchemy engine), etc.)
also need to implement setter. Will enforce you to have to close connection first.
