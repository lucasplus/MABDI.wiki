## Language Characteristics 

* Interpreted - (for the most part) Internally, Python converts the source code into an intermediate form called bytecode and then translates this into the native language of your computer and then runs it.
* Portable - interpreters exist for most major platforms.

## Resources

* [Programiz](http://www.programiz.com/python-programming) - has great tutorials and examples of key concepts. 
* [Hitchhiker's Guide to Python](http://docs.python-guide.org/en/latest/) - A community created documentation to python
* [The Little Book of Python Anti-Patterns](http://docs.quantifiedcode.com/python-code-patterns/)
* [Look at many modules with examples](https://pymotw.com/2/contents.html)

## Language details

* Decorators [info](http://www.programiz.com/python-programming/decorator)
  * A method to add functionality to existing code. 

* Property [info](http://www.programiz.com/python-programming/property)
  * Can be used to define custom setters, getters, del, and docstring for any object. Usually a member of a class. 

* Namespaces and scope [info](http://www.programiz.com/python-programming/namespace)
  * Namespaces are a collection of names. 

* Class [info](http://www.programiz.com/python-programming/class)
  * Class functions that begin with double underscore (__) are called special functions as they have special meaning
  * `__init__()` - the constructor of the class. Usually used to initialize variables
  * Attributes of an instance (members) can be created on the fly and not affect the other instances.

* Inheritance [info](http://www.programiz.com/python-programming/inheritance)

* Iterating
  * Iterables and Yield [stackoverflow explanation](http://stackoverflow.com/questions/231767/what-does-the-yield-keyword-do-in-python)
  * [How to use Python's enumerate and zip to iterate over two lists and their indices.](http://www.saltycrane.com/blog/2008/04/how-to-use-pythons-enumerate-and-zip-to/)

### Packages [info](http://docs.python-guide.org/en/latest/writing/structure/#packages)

* Creating a package
  * Best practices concerning `__init__.py` [info](https://www.reddit.com/r/Python/comments/1bbbwk/whats_your_opinion_on_what_to_include_in_init_py/)
  * [Presentation all about import](http://www.dabeaz.com/modulepackage/ModulePackage.pdf) - Does not look into packaging which is kinda nice. [referenced video](http://www.pyvideo.org/video/1707/how-import-works)
* Structuring a package
  * [Structure - Learn Python the Hard Way](http://learnpythonthehardway.org/book/ex46.html#video) - pip and nose
  * [Structure - Writing idiomatic python (star)](http://www.jeffknupp.com/blog/2013/08/16/open-sourcing-a-python-project-the-right-way/)
    * [Cookiecutter](https://github.com/audreyr/cookiecutter#python)
      * [blog of step by step](http://www.pydanny.com/cookie-project-templates-made-easy.html)
* Publishing a package
  * [Step through of using python packaging](http://foobar.lu/wp/2012/05/13/a-comprehensive-step-through-python-packaging-a-k-a-setup-scripts/)
  
* Publishing in develop mode
  * [from python-packaging docs](https://python-packaging-user-guide.readthedocs.org/en/latest/distributing/#working-in-development-mode)
  * `python setup.py develop` install your package locally. You can also do it with pip
## Misc.



## Discussions 

* [Structuring your Project](http://docs.python-guide.org/en/latest/writing/structure/)
* [Single quotes vs. Double quotes](http://stackoverflow.com/questions/56011/single-quotes-vs-double-quotes-in-python)
* [List Comprehensions](https://docs.python.org/2/tutorial/datastructures.html#list-comprehensions) - List comprehensions are more pythonic than maps and filters. 


* [pretty print](http://stackoverflow.com/questions/633127/viewing-all-defined-variables)
* [confused between \__str__ and \__repr__](http://stackoverflow.com/questions/12448175/confused-about-str-in-python)