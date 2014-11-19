### C++
Though we are not as 'rigid' as the original post, we do force the [Linux Kernel coding guidelines](https://www.kernel.org/doc/Documentation/CodingStyle) to all developers. Even if PaGMO is written in C++, most of those rules do apply. For those that do not, please find in the already existing code an example of what you are trying to write and stick to its formatting. Do not invent new conventions. Ever.

There is only one golden rule in PaGMO, one with NO EXCEPTIONS. 
We call this the Biscani rule :"THOU SHALL NOT USE delete IN ANY PART OF PaGMO". If you think you need delete, then you should immediately stop coding and go back to agriculture.

### Python
We use the [PEP8](http://legacy.python.org/dev/peps/pep-0008/) coding conventions with soft-tabs of 4 spaces. Please use a tool like to [pep8](https://pypi.python.org/pypi/pep8) or [autopep8](https://pypi.python.org/pypi/autopep8/) to check your code before committing or issuing a pull request.
