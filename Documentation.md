# 0 Motivation
In each and every project in the world of engineering, documentation is one of the most important tasks. Unfortunatly most engineers find it hard to believe that anybody else than themselves has to work with a specific product devoleped by them. In softwareengineering we are often confronted with difficulties that cant be easiely solved by on prgrammer alone. Therefore we need to communicate with each other while working on different problems, to solve the whole puzzle. Working on Kvasir is such a project, in which each of us encounters difficulties beyond the understanding of the other programmers working on this library. The easyiest way to let others know about our problems and let them be part of our solution, is by documenting the code we are writing. Hence it might be inevitable to set up some rules for documentation in Kvasir.

# 1 Code Preface
Each sourcefile in Kvasir included should have a suitable preface which describes in short sentences what that file is all about.
The preface should include following information:
* Functionality of the file
* List of current problems 
* List of requested functions or classes
* Optional signature dictionary (may include contact details) (see next chapter)

# 2 Function, Class and Namespace Preface
If possible every module of the library should be understandable for all the programmers working on Kvasir. Regarding different levels of programming skills of each participant not every line of the code may be easy to understand for others. Thus, every module should have a short description, signed by the original author of the module. The signature ought to be brief and may also be a pseudo, linked to a line in the signature dictionary.

# 3 UBM (unidentifiable bug in module)
Should someone encounter a bug within a module, that he/she/it cant solve by its own, the specific line or module should be commented in the first line of appearance of the error, so that others may help.

### to be continued.... 