For each program, a python script must be written for it. These scripts must be a child class of `ProgDef` under `template.py` and use the classes defined under `common.py`

### Example

Let's assume we want to add a configuration for a program named `example`. The script should have the same name as the program name suffixed with '.py' (`example.py` in this case) and the class should do the same (`class example` in this case).

The program must provide three functions, as explained in the script below.

````python
from .template import ProgDef
from .common import RuleTree, Rule, Section

# ProgDef is a template for defining every program
class example(ProgDef):

    # Under init, the rules for configuration are defined
    # The configuration is stored under self.config
    def init(self):
        # implementation

    # This function returns the path to store the configuration of the desired program
    def get_default_path(self):
        # implementation

    # Save outputs the configuration changes to the desired location
    def save(self):
        # implementation
````

Defining each function is described below.

#### Configuration rules (`init()`)

The `common.py` provides basic functions and classes for defining rules for the target config.
The configuration is stored under a variable named `self.config`, which is of type `ConfigElement`. 
Setting the rules to the proper value is managed by the back-end. The objective here is defining what to change.

Let's say we have the following config file, for a window manager, and we want to grab the first and
second `red` variables separately.
````
red: #FF0000
green: #00FF00
blue: #0000FF

button {
    red: #FF0000
}
````

Here is how we would define the `init()` function for such a file. For more info, view the API
definitions in the sidebar. The rules are defined using regex. For help with regex, [regex101.com](https://regex101.com) is recommended.

````python
    # self.config is of type ConfigElement
    # There are three subclasses: RuleTree, Rule and Section
    # Rule defines a single rule for configuration (e.g. titlebar color)
    # Section is a part of configuration to isolate from the rest
    #    (i.e. two variables with the same name are stored in different sections)
    # RuleTree is essentially a tree of Rule types
    def init(self):
        space = r'[ \t]+'
        key = r'(\S+)'

        self.config = RuleTree(

            # searches for 'red: $keyword'
            Rule(r'red:' + (space+key), {
                # Here, red is the value in the global theme file
                # and '1' is the capture group, captures '$keyword'
                'red':    1}),

            Rule(r'green:' + (space+key), {
                'green':    1}),

            Rule(r'blue:' + (space+key), {
                'blue':    1}),

            # This Section isolates 'bar {}'
            # Since this is a tree, this can even contain more Sections
            Section(r'([ \t\n]+|^)bar', '{', '}',
                Rule(r'red:' + space + key, {
                    'red':    1{)
            ) # close Section 'bar {}'
        ) # close RuleTree
````