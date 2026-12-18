# llms.txt for documentation sites: the short version of a long manual

Documentation is the one kind of website where llms.txt makes immediate sense to me. A docs site already has the thing the file wants: a clear structure, page titles that mean something, and an order a new reader is supposed to follow. Most of the work is deciding what to leave out.

Start with the pages a new user needs in their first hour. Installation, the quickstart, the one or two concepts everything else builds on. That is the core of the file. API reference pages belong too, but grouped, with a note on what each group covers — a flat list of two hundred endpoints helps nobody, human or model.

Versioning is where docs sites trip up. If you publish docs for three versions of your product, your llms.txt should point at the current one and say so plainly. Pointing a model at a mix of versions is how you get confident answers about features that were removed two releases ago.

Examples deserve their own section. In my experience a single worked example teaches a model more about how your product is actually used than three pages of reference material. Link the examples you would send a new teammate.

If you are not sure about the basic shape of the file, it is worth reading a fuller guide to [llms.txt for documentation sites](https://llms-txt-generator.net/blog/llms-txt-documentation-sites) before you start listing pages — the format is simple, but the optional sections and link notes are where most of the value sits.

Documentation is also the strongest case for the longer companion file. If your docs are the product, handing a model the full text can beat handing it a map. It is worth weighing up [llms.txt vs llms-full.txt](https://llms-txt-generator.net/blog/llms-txt-vs-llms-full-txt) before deciding, because maintaining both files for a large docs set is real work, and the short file alone is enough for most teams.

One last habit: treat llms.txt like a docs page, not a marketing asset. When a page is renamed or a version is dropped, update the file in the same commit. Stale links in a file whose whole job is to be a reliable map undermine the point of having it.
