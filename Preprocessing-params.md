When running preprocessing you have to specify --prep-params option:
TBD

Snippet from the project

```python
class PreprocessingParam(str, Enum):
    EN_ONLY: str = 'enonly'
    NO_COM_STR: str = 'nocomstr'
    SPL: str = 'spl'
    # 0 - no_splitting
    # 1 - only camel-case, underscore splitting
    # 2 - camel-case, underscore; splitting of numbers
    # 3 - camel-case, underscore; splitting of numbers; same-case splitting
    # 4 - camel-case, underscore; byte-pair encoding (bpe)
    NO_SEP: str = 'nosep'
    NO_NEWLINES_TABS: str = 'nonewlinestabs'
    NO_LOGS: str = 'nologs'``