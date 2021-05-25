Follow these steps when building the documentation:

1. Navigate to `/docs` in the command prompt. Make sure that you're in the base environment (e.g. "pytorch") that contains the sphinx_rtd_theme. If not, you can install it with `conda`.
2. Enter `$ make clean` to remove the existing documentation. You will also need to delete the `docs/source/auto_examples` folder by hand.
3. Enter `$ make html`. All the lines should execute successfully.
4. Check on the build by opening the `/docs/_build/html/index.html` file and verifying that it looks ok.
5. Run the /preprocess.py file to generate the README.rst. This combines separate .rst files into a single file. After running, you will need to go into the README.rst file and remove the `..code_block` directives, and realign the text.
5. Commit with `git` and push to the remote repository.
