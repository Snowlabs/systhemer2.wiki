For each program, a python script must be written for it. These scripts must be a child class of `ProgDef` under `template.py` and use the classes defined under `common.py`

### Example

Let's assume we want to add a configuration for a program named `example`. The script should have the same name as the program named suffixed with '.py' (`example.py` in this case) and the class should do the same (`class example` in this case)

````python
from .template import ProgDef
from .common import RuleTree, Rule, Section

# ProgDef is a template for defining every program
class example(ProgDef):

    # Under init, the rules for configuration are defined
    # RuleTree, Rule and Section are all types used for defining these rules
    def init(self):

    # Save outputs the configuration changes to the desired location
    def save(self):
````