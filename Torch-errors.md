## Import errors

### ImportError: dlopen: cannot load any more object with static TLS
```
ImportError: Failed to import test module: langmodel.decode_text
Traceback (most recent call last):
  File "/home/travis/miniconda/envs/fastai/lib/python3.6/unittest/loader.py", line 428, in _find_test_path
    module = self._get_module_from_name(name)
  File "/home/travis/miniconda/envs/fastai/lib/python3.6/unittest/loader.py", line 369, in _get_module_from_name
    __import__(name)
  File "/home/travis/build/hlibbabii/log-recommender/tests/langmodel/decode_text.py", line 3, in <module>
    from logrec.langmodel.utils import beautify_text
  File "/home/travis/build/hlibbabii/log-recommender/tests/../logrec/langmodel/utils.py", line 5, in <module>
    from fastai.core import to_np, to_gpu
  File "/home/travis/build/hlibbabii/log-recommender/logrec/../../fastai-fork/fastai/core.py", line 2, in <module>
    from .torch_imports import *
  File "/home/travis/build/hlibbabii/log-recommender/logrec/../../fastai-fork/fastai/torch_imports.py", line 3, in <module>
    import torch, torchvision, torchtext
  File "/home/travis/miniconda/envs/fastai/lib/python3.6/site-packages/torch/__init__.py", line 56, in <module>
    from torch._C import *
ImportError: dlopen: cannot load any more object with static TLS
```

#### Solution (no sure)
move `import torch` up or down  


