Note: The problem is more generally not only about the `(py, test)` pair but the `(py, test, docs)` triple. 

The problem: Reducing boilerplate to increase (ease of) reuse to go from one of the `(py, test, docs)` triple to the others.

Highlights:
* reuse test code as documentation (see [test2doc](https://github.com/i2mint/test2doc))
* reuse notebooks as documentation (search online)
* reuse notebook as tests (search online)
* test documentation (beyond doctests -- e.g. testing code blocks in markdown files)


## Reusing notebooks as documentation

Among possible tools, there is [fast-nbdev](https://github.com/fastai/nbdev) that allows to do (description taken from the link): 
* Automatically generate docs (searchable, hyperlinked) from Jupyter notebooks.
* Fine-grained control on hiding/showing cells
* Ability to write tests directly in notebooks without having to learn special APIs. 
* Continuous integration (CI) comes setup for you with GitHub Actions out of the box, that will run tests automatically for you. 