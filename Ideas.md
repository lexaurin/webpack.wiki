# Ideas

* Only emit a warning if a module in a try block is missing.
* Default throw error on first error, option collectErrors will store errors in stats.errors and do not throw.
* Throw `WatchError` if watch mode cannot continue (i. e. loader changed)
* Multi process compilation (option multiProcess, true|number|false, default false)
* profile option which collect statictics for bundling, to find performance issues.
* A tool for graphical output of the stats (i. e. as svg)
* Save/load cache to/from file