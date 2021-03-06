**## **#**From 3 discused documentation tools, selected documentation tool is Sphinx**

# **PyDoc For Python Code Documentation**

The pydoc module automatically generates documentation from Python modules. The documentation can be presented as pages of text on the console, served to a Web browser, or saved to HTML files. For modules, classes, functions, and methods, the displayed documentation is derived from the docstring ( __doc__ attribute) of the object, and recursively of its documentable members. Pydoc can be started with the following command(if python is installed)
` python -m pydoc`

**For python math library:**

`Python -m pydoc math`

This returns a description of the library and the built-in functions
Accordingly -k for (search by keyword), -n(search by hostname), -p(search
by portname), -b(opens the default browser), -w(create and write on a html
file)

**Advantages:**
* Generates web-page from source python documentation
* Provides easy-to-understand guidelines
* It can launch a web-server that other programmers can read or see how to use the source code.
* Don’t have to import module to interact
* Search by particular keyword, HTTP server, port no is available
* One can access the browser through this
* Create and write on a particular file can be done by this

**Disadvantages:**
* Supports only for python language
* Poor styling property.


# **Documentation tool Sphinx**

Sphinx is a tool completely made from python with the help of other technologies like HTML,CSS, JavaScript and few other libraries which helps create documentation cleanly.

First requirement needed to use Sphinx is python.

**Installation process:**

* If python is installed through anaconda then command for installing Sphinx : 
  `conda install sphinx`
* For installing Sphnix with python package manager command for installing:
  `pip install -U Sphinx`
  To check Sphnix is installed properly in system write:
  `sphinx-quickstart`

After starting Sphinx it will ask some questions press enter then .

Write answers for questions such as project name , version, author name ,release On Source file suffix (.rst) , by default it is restructure suffix , also tweaking user can use markdown files as well.

Name of your master document (without suffix) is by default index , it can be also changed as main.

`Do you want to use the epub builder (y/n) [n]: n`

There will be questions for custom documentation . Answer them according to the project specifications.

`Create Makefile? (y/n) [y]: y`

`Create Windows command file(y/n) [y] : y(if in windows and &#39;n&#39; for linux or other operating system)`

After this , configuration is ready.

On going to the folder, files and templates are empty , but by compiling project and code files it will get filled up.

* make html will generate the source sphinx file .
* Create a folder in which the sphinx rst files will be saved (for example, suppose name of the folder is rst) , in source folder there
  will project python codes.then open command prompt in Sphinx folder. Type :
  sphinx-apidoc -o rst source
* Then for watching as html file type:
  make html

**Advantages of Sphinx:**
* High-speed indexing
* High-performance search
* Support distributed search;
* Support phrase search
* Provide document summary generation
* Can provide search services as a storage engine for MySQL

**Disadvantages of Sphinx:**
* Another external dependency (though somewhat mitigated by Sphinx being installed internally).
* Not an API generation documentation tool – designed for handwritten documentation (user guides), but has a plugin to
  automatically extract documentation from source code. Might be a bit tricky to set up.
* Since it’s not an API documentation tool, generating call/inheritance graphs might be difficult.


# **Pycco For Source Code Documentation**

“Pycco” is a Python port of Docco: the original quick-and-dirty, hundred-line-long, literate-programming-style documentation generator. It produces HTML that displays your comments alongside your code. Comments are passed through Markdown and SmartyPants, while code is passed through Pygments for syntax highlighting.

**Project Setup:**

_Clone the repo:_

   `$ git clone git@github.com:mjhea0/django-todo.git`

_Setup virtual env:_

   `$ cd django-todo`

   `$ virtualenv --no-site-packages venv`

   `$ source venv/bin/activate`

_Install the requirements:_

   `$ pip install -r requirements.txt`

_Sync the database:_

   `$ cd todo`

   `$ python manage.py syncdb`

**Generate some docs:**

Getting started is simple:

   `$ pip install pycco`

Then to run it you can use a command like:

   `$ pycco todos/*.py`

Note this way you can specify individual files or a directory of files. Executing the above command on our TODO repo generates the following outcome:

   `pycco = todo/todos/__init__.py -> docs/__init__.html`

   `pycco = todo/todos/models.py -> docs/models.html`

   `pycco = todo/todos/tests.py -> docs/tests.html`

   `pycco = todo/todos/views.py -> docs/views.html`

In other words, it generates the html files (one for each python file) and dumps them all in the “docs” directory. For larger projects you may want to use the -p option that will preserve the original file paths.

For example:

   `pyccoo todo/todos/*.py -p`

Will generate:

   `pycco = todo/todos/__init__.py -> docs/todo/todos/__init__.html`

   `pycco = todo/todos/models.py -> docs/todo/todos/models.html`

   `pycco = todo/todos/tests.py -> docs/todo/todos/tests.html`

   `pycco = todo/todos/views.py -> docs/todo/todos/views.html`

Notice that it has stored the documentation for the todos app under the “docs/todo/todos” subfolder. By doing this it will be much easier to navigate the documentation for a large project as the documentation structure will match the code structure.

**Disadvantage:**
Not a popular documentation tool for python, as the resources about this tool on respect of using for python are also limited.
