Well, I develop on http://thonny.org on a Windows box, because Python Visual Studio is enormous and sluggish on this (and, can't be bothered to figure out any IDE that doesn't have a big green "RUN THIS THING").

Seriously, very pleased with Thonny.

Wish it did its static checking as rigorously as the Github defaults.  HINT HINT

Testing
=======

If you put the pytest test_frotz.py in the same directory as your sources, everything works transparently.  It's just messy and not modular.

If you subdivide into what I interpret as the 'conventional' directory format:

    PyRogue/
    |-- pyrogue/
    |   |-- [sources].py
    |
    |-- tests/
    |   |-- __init__.py
    |   |-- test_[things].py
    |
    |-- setup.py  [I haven't gotten to this yet]
    |-- README.md
    |-- TODO.md [the infinite task list]

Then invoking pytest from the PyRogue directory and having it collect from test/ but having those import from pyrogue/ is tricky.  It involves reading a lot of lies on the Internet and distilling it down to PyRogue/run_tests.py that does a very creepy-looking modification to sys.path and a direct invocation to pytest.main(["tests"]).

If there's a simpler procedure, please let me know.  I wrestled with this for far longer than desirable.

It means that tests/test_frotz.py can't be invoked directly because of import path problems, but everything else appears to be intuitive.  Import pyrogue/thing as "import thing" rather than "import pyrogue.thing".  Invoke everything from run_tests.py, which works correctly in Thonny and if I had created that originally would have caught obvious problems earlier.

I hope this works.  I burned a lot of GitHub Action Minutes (sounds like an exciting TV show) on getting this semi-functional.
