# Abstract

Given a code pattern that needs to be fixed for any reason, including:

- Upgrade source from Python 2 to Python 3
- Backporting source from Python 3 to Python 2
- Refactoring existing Python 3 code to improve it

The ideal approach is to automate the fix so the community at large can benefit from it. Note that external fixer suites (outside of a fork, that is) will be supported once [#12](https://github.com/ryanwersal/crosswind/issues/12) is complete and crosswind is available on pypi.

# Determine Fixer Suite

So you know what fixer you want to create and a few samples of the pattern to work off of. Now you need to figure out what suite is most suitable. The suites that exist as of this writing are:

| Name | Description |
| :--- | :---        |
| two_to_three | Forked from lib2to3 and enhanced to help port source from Python 2 to 3 |
| three_to_two | Forked from lib3to2 and refined to support backporting from Python 3 to Python 2.7 |
| pessimist | Collection of new fixers that are pessimistic in nature and likely over defensive but helpful for safe porting |

Once you decide on a suite it is time [to open an issue](https://github.com/ryanwersal/crosswind/issues/new) with these details to communicate to the project and community a desire to create a fixer. This can help collect further code samples to help ensure the fixer is robust for a variety of codebases.

# Create Fixer File

Once the issue is created you're welcome to get started on the required code changes while discussion is ongoing. The first step is to create a new python file named `fix_<name>.py` where the name is any word or underscored collection of words to describe the fix accurately and succinctly.

A fixer has a few key sections:

- Imports including several from the crosswind library
- A class that inherits from `fixer_base.BaseFix`; the name of the class _must_ match the name of the file (example: `fix_my_issue.py` would be `FixMyIssue`)
- A `PATTERN` that identifies the grammar pattern for the fixer to match against
- A `transform` function to mutate existing nodes/leafs or create new nodes/leafs to alter the source

# Create Test File

# How to Test

# Contribute