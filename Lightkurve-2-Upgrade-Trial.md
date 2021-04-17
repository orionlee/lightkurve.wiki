## Lightkurve 2 Upgrade Trial

The trial is done: 
- against v2.0 alpha build with [commits on Sep 14, 2020](https://github.com/KeplerGO/lightkurve/tree/bb5e5d23a985a4cad3b3d4db6ce8d4c94d31f66a). 
- with a set of existing Lightkurve v1-based codes that primarily load TESS LightCurve files and plot them. See the [notebook](https://github.com/orionlee/PH_TESS_I_LightCurveViewer/blob/upgrade_to_lightkurve2/TIC_Lightcurve_Viewer.ipynb).
- It took me about 2 hours to get the basic plotting functioning again, ignoring all the deprecation warning.

Overall:
- I can't be sure, but I feel the Lightkurve v2-based plotting feels less snappy: the plots are built on top of `LightCurve.scatter()`
- Some code changes are needed detailed below. A few are a bit tricky, marked as **`(TRICKY)`**.

## Breaking changes that require code modifications:

- replaced `LightcurveFileCollection` with `LightcurveCollection` . Can be done automated

- `LightCurveFile.get_header()` calls replaced by `LightCurve.meta`. Can be semi-automated with the following regexp search-replace:
```
Search: [.]get_header\(\)\[([^\]]+)\]
Replace: .meta[$1.lower()]
(In visual studio code: .meta[\L$1])
```

- `LightCurve` object's `time`, `flux`, `flux_err`, `quality`, etc. become `astropy` objects tied with units, rather than plain numbers.
  - In many cases, you'd need to use `.value` to access the plain numbers to work with other APIs.
  - e.g., if you use `matplotlib` to do your own plotting, e.g. `ax.scatter(lc.time, lc.flux)`, the `lc.time` needs to be replaced with `lc.time.value`
     - For `matplotlib` case, if v2's `lc.time` is passed, matploblib raises `ValueError: setting an array element with a sequence.` after executing for a long time.
  - **`(TRICKY)`** plain python `min(lc.time)`  (or `max`, etc.) is very slow but functional. Replace such calls with astropy Time's native min/max: `lc.time.min()`
  - `lc.quality` likely needs to be replaced with `lc.quality.value`: e.g., if you need to do bitwise AND to create a mask.

- Avoid doing equality check (`==`) with `LightCurve` object.
  - doing `==` check with v2 `LightCurve` objects will run for a long time, with a warning
```
astropy\table\table.py:3184: FutureWarning: elementwise == comparison failed and returning scalar instead; this will raise an error or perform elementwise comparison in the future.
  result = self.as_array() == other
``` 
  - In many cases, you actually would want to use `is` check rather than `==` check.
  - **`(TRICKY)`** If you use `ipywidget`'s `interact()` to create an interactive plot, passing a fixed LightCurve object to the plots' update function with `fixed(lc)` will work, but takes a long time.
    - `ipywidget`'s `fixed()` does some equality check in their implementation.
    - See [example](https://github.com/orionlee/PH_TESS_I_LightCurveViewer/blob/63b321d2fd5e3f12787463d887507c11b07171ed/tic_plot.py#L482) for such usage of `fixed` in plotting a lightcurve interactively.
    - One way to get around it is to avoid passing `LightCurve` to the update function by setting it in a global, supply it in a closure, etc.

- `LightCurve.to_pandas()` no longer accepts `columns` argument. Can be semi-automated with the following regexp search-replace:
```
Search:  [.]to_pandas\(([^)]+)\)
Replace: .to_pandas() # lkv1: $1
```
- The DataFrame from `to_pandas()` could be slightly different in columns / data type.
  - `df['time']` is no longer there, it is replaced by `df.index`, the values id `panda`'s native `Timestamp` type

- Note: The [actual code changes](https://github.com/orionlee/PH_TESS_I_LightCurveViewer/commit/4d9065abce4a8fdb3985c03dba5d6d869b4daff8) involved in the trial. 



