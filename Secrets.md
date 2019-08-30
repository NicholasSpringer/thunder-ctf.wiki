# Secrets
Secrets are integers that the player tries to find as the object of the level. The secret is generated either in the "initialization" of the level if it gets inserted into the the deployment configuration template, or in the "setup" of the level if it gets inserted into the deployed infrastructure using an API.

# Generating Seeds
Secrets are based on the hash of the level seed, a globally constant value, and the project id of the player. Before a level can be deployed, it needs a seed stored in the config. To generate seeds for levels, run:

`python3 thunder.py add_levels [level-name] [level-name]...`

# Generating Secrets
Secrets can be generated using the [`core.framework.levels.make_secret()`](http://thunder-ctf.cloud/pydocs/framework/levels.html#framework.levels.make_secret) function, which takes the level path as an argument, and optionally takes the length of the desired secret, which, if included, will slice the generated secret to the given length.