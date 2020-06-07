# memory profiling

## tools
* [Pympler](https://pythonhosted.org/Pympler/). Дамп объектов в памяти.
    ```
    >>> from pympler import tracker
    >>> tr = tracker.SummaryTracker()
    >>> function_without_side_effects()
    >>> tr.print_diff()
      types |   # objects |   total size
    ======= | =========== | ============
       dict |           1 |    280     B
       list |           1 |    192     B
    ```
* [objgraph](https://mg.pov.lt/objgraph/)
