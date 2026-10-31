# Rich progress

1. [Simply track progress](#simply-track-progress)
2. [Create a progress bar](#create-a-progress-bar)
3. [Customization](#customization)
4. [Extra columns](#extra-columns)

Progress bars are derived from [rich progress bars](https://rich.readthedocs.io/en/stable/progress.html). These custom progress bars are derived from pytorch-lightning's default [rich progress bars](https://lightning.ai/docs/pytorch/stable/common/progress_bar.html#richprogressbar) with some tweaks. Colors and layout ~~and columns~~ are fixed. See [Customization](#customization) for more details.

The code samples all assume previous declarations as well as:

```py
from time import sleep
from nob import progress
```

## Simply track progress

Wrap around an `Iterator`

```py
for _ in progress.track(range(100)):
    sleep(0.01)
```

The number of total items will be automatically detected (if the iterator has a `__len__` method). Otherwise, you can specify it with the `total` argument. Pass `None` for iterators with no length and `-1` to use the automatic detection (which is the default).

## Create a progress bar

Get more control - don't only track iterators. Do not forget to:

1. create a bar,
2. create a task,
3. enter the bar scope,
4. and to advance your task(s).

```py
bar = progress.progress()                     # 1
task = bar.add_task("Working...", total=100)  # 2
with bar:                                     # 3
    for _ in range(100):
        sleep(0.01)
        bar.advance(task)                     # 4
```

The number of total items is not automatically detected here, since we don't interact with the iterator. Each bar you create has a `known_total` attribute that is `True` by default, and is used to determine whether the total number of items will be known when the progress bar starts. Each task is created with `total=100` by default, so you should almost always specify it yourself.

You can create as many bars as you want, and as many tasks per bar as you like. Each task within the same bar will auto-align their descriptions unless the bar context is exited and re-entered.

## Customization

The progress bars have a very restricted set of customization options. The layout is fixed to:

```py
{task.description} {progress.bar} {task.completed}/{task.total} {task.elapsed} • {task.remaining} {task.throughput}
```

meaning the examples above will render as:

```txt
Working... ━━━━━━━━━━━━━━━━━━━━ 100/100 0:00:01 • 0:00:00 95.49/s
```

with colors and styles that match the rest of the library. The only customization options are:

- `show_percentage`: Whether to show the percentage of completion instead of the "completed/total" format. Particularly useful for tasks with a large total number of iterations.
- `hide_time`: If you don't want to show the elapsed and remaining time, set this to `True`. The remaining time is hidden if the total number of iterations is unknown.
- `hide_processing_speed`: Hides the processing speed if set to `True`.
- `human_format`: If `True`, the "completed/total" and throughput will be shown in a human-readable format (e.g., "1.5k/10k" instead of "1500/10000" and "1.5k/s" instead of "1500/s"). This is `True` by default.
- `unit`: A string so that "completed/total" and throughput will show the unit (e.g., "1.5kB/10kB" instead of "1.5k/10k" and "1.5kB/s" instead of "1.5k/s" for `unit="B"`). This is an empty string by default.

For long running tasks with low throughput, you may customize the `speed_estimate_period` (`float`, default `30.0`) to change the time window used to estimate the processing speed in seconds. If advance events are slower that this time window, the bar will show a worse ETA and won't show throughput.

## Extra columns

Use the `extra_columns` argument to add extra columns to the progress bar.

The following code example shows an additional "loss" field being updated each time the bar advances:

```py
bar = progress.progress(extra_columns=(progress.MetricsColumn(),))
task = bar.add_task("Training", total=100, loss=1.0)
with bar:
    for i in range(100):
        time.sleep(0.1)
        bar.update(task, advance=1, loss=1.0 - i * 0.01)
```
