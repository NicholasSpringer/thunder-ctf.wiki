# Level Initialization
Initialization is the step of level creation where anything that needs to get passed to the configuration template gets generated. It also can include anything else that needs to happen before the deployment gets sent to the deployment manager.

# Implementation in thunder/a1openbucket
The intialization in `thunder/a1openbucket` only does one thing: generate a random integer called a "nonce" that can be used in the bucket name to avoid namespace conflicts, as buckets are required to have globally unique names. It also stores the bucket name for use later during level setup.
#### core/levels/thunder/a1openbucket/a1openbucket.py
```python
LEVEL_PATH = 'thunder/a1openbucket'
RESOURCE_PREFIX = 'a1'


def create():
    # ---------Level Initialization---------
    # Create randomized bucket name to avoid namespace conflict
    nonce = str(random.randint(100000000000, 999999999999))
    bucket_name = f'{RESOURCE_PREFIX}-bucket-{nonce}'
    # --------------------------------------
```