# Rich progress

1. [Simply track progress](#simply-track-progress)
2. [Create a progress bar](#create-a-progress-bar)

The code samples all assume previous declarations as well as:

```py
from time import sleep
from nob.progress import progress, track
```

## Simply track progress

Wrap around an `Iterator`

```py
for _ in track(range(100), total=100):
    sleep(0.01)
```

## Create a progress bar

Get more control. Do not forget to enter the progress scope and to advance it.

```py
bar = progress()
task = bar.add_task("Working...")
with bar:
    for _ in range(100):
        sleep(0.01)
        bar.advance(task)
```
