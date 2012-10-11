# Ideas

* Only emit a warning if a module in a try block is missing.
* Default throw error on first error, option collectErrors will store errors in stats.errors and do not throw.
* Save/load cache to/from file
* Merge different chunks to reduce to number of http requests and join shared code.
 * Based on chunk probability
 * Based on maximum number of chunks