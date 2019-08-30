# Level File Structure
A template for creating levels can be found at `levels/community/template`. When creating a level, we recommend copying and renaming the folder as a starting point.
## Level Path
Levels are stored in the `thunder-ctf/core/levels/` directory, but each level should be part of a level package, which is a subfolder of the `levels` directory. The level is identified by its "level path," which is the relative path of the level folder from the `levels` directory. For the level displayed below, the level path is `thunder/a1openbucket`.

![](img/level-structure.png)

## Level Files
Each level folder should have these 3 files (the hints file is not absolutely mandatory) along with any other files that the level uses:
- `[level-name].py` (level python module)
- `[level-name].yaml` (level deployment configuration)
- `[level-name].hints.html` (level hint page content file)

# Level Python Module
The python module of a level must implement two functions: `create()` and `destroy()`.

## create()
The `create()` function is called when the player runs:

`python3 thunder.py create [level-name]`

This function should set up everything necessary for the player to play the level. More detail on implementing this function can be found in the [Level Design](https://github.com/NicholasSpringer/thunder-ctf/wiki/Level-Design) sections of this guide.

## destroy()
The `destroy()` function is called when the level is active and the player runs:

`python3 thunder.py destroy`

This function should get rid of everything created by `create()` and reset the GCP project to its default state.
Usually, all the function just deletes the start files it created and deletes the level deployment:
```python
from core.framework import levels
from core.framework.cloudhelpers import deployments

...

def destroy():
    # Delete starting files
    levels.delete_start_files()
    # Delete deployment
    deployments.delete()
```
However, if the level creates anything that the deployment manager cannot delete, it should also be deleted by `destroy()` (IAM entries and non-empty buckets, which the deployment manager cannot delete, are automatically deleted by [`deployments.delete()`](http://thunder-ctf.cloud/pydocs/framework/cloudhelpers/deployments.html#framework.cloudhelpers.deployments.delete)).

# Level Deployment Configuration
Each level includes a YAML file for the top-level configuration of the level deployment, which specifies which Google Cloud resources should be deployed. For more information on the Deployment Manager and creating deployment configurations, see [Google's Documentation](https://cloud.google.com/deployment-manager/docs/fundamentals). More information on how the configuration should be implemented and used can be found on the `Deployment` page of this guide. 

# Hints Page Content File
The hints file is used to generate a hints HTML page like the ones found on thunder-ctf.cloud. The file contains multiple "blocks" of HTML, each of which are seperated by:

`\n---\n`

The first of these blocks is the "intro," which is displayed in the yellow hint box by default, and should include instructions on how to start the level. The last block is the "level writeup," which is displayed when the player clicks the "show level writeup" button, and should describe the concepts and context behind the level. The blocks between the first and last are the "hints" of the level, which should incrementally help the player solve the level.
The following hints content file generates [this page](thunder-ctf.cloud/community/template.html).
#### `core/levels/community/template/template.hints.html`
```html
<h3>Setup:</h3>
<p>Your virtual environment must be active to use thunder.py:</p>
<pre>source ../env-tctf/bin/activate</pre>
<pre>python3 thunder.py create thunder/a1openbucket</pre>
<h3>Intro:</h3>
<p>[put your instructions here]</p>
---
<p>This is the first hint</p>
---
<p>This is the second hint</p>
---
<p>This is the writeup<p>
```
To generate a hints page for your level, just create a \[level-name].hints.html file for your level, add your level to the level list:

`python3 thunder.py add_levels [level-name]`

and then generate the hints page:

`python3 thunder.py generate_level_docs`

# Other files
Any other files that your level uses should be included in the level folder. This may include cloud function code, custom deployment manager templates, or files to upload to buckets, or any other necessary file. These files can be accessed in scripts with the relative path `core/levels/...`.