This page holds a summary of the hack day, including projects started/completed, things that were learned, and selling points for future hack days.

Total number of git commits: 32 + 6 + 5 (**everyone update this!**)

# Projects

The following projects were worked on. Indicate the progress you made, and include everyone you remember who helped work on it.

- **Markov Chain Crown Call ([kevin](https://github.com/kgullikson88))**: This was just a fun little project, but I compiled ~100 old crown call emails into a corpus for the markov chain model, which then generated random text.

- **Packaged and Organized my old python scripts to make them more easily installable/usable by others ([kevin](https://github.com/kgullikson88))**: I use a large and unorganized [repository](https://github.com/kgullikson88/General) as a library that much of my code calls upon. The problem with this is that it uses a custom PYTHONPATH and requires several packages that are not specified anywhere. This makes it very difficult to include analysis code in my scientific papers, thereby hurting its reproducibility.  During the hack day, I compiled them all into a [new repository](https://github.com/kgullikson88/gullikson-scripts) that is much more organized, and more importantly includes a `setup.py` script to make the repository easily installable. I was not able to document the code very well, or get it onto the pypi server for absolutely painless installation.

- **q2 Tutorial, part 6 ([ivan](https://github.com/astroChasqui))**: I have a Python package that facilitates working with MOOG as well as isochrones for stellar parameter determination, an all-in-one sort-of package. This code has a [tutorial](https://github.com/astroChasqui/q2_tutorial), which before Hack Day had only a description of the MOOG-related functionality. I began writing a new part to this tutorial, one which describes the isochrone implementation. I also recruited three new more users of this code!

- **Packaged up the pyGadget library and set up [Sphinx auto-documentation](http://www.sphinx-doc.org/en/stable/) ([Jacob](https://github.com/hummel))**: I have been developing a toolkit for analyzing [GADGET](http://wwwmpa.mpa-garching.mpg.de/gadget/html/index.html) simulation data in python using pandas dataframes, which I've been calling [pyGadget](https://github.com/hummel/pyGadget).  The library handles extracting fields of interest from a simulation snapshot while coherently dealing with conversions from comoving to physical units, factors of the Hubble constant, and coordinate transformations. These are basic and universal problems encountered by people trying to analyze GADGET data; automating the process makes it much faster to get down to the actual business of doing science.  I also made a demo to show Jason how to visualize SPH particle data within this framework, and recruited Aaron to help me package everything and set up documentation.

# Lessons learned

- Anaconda is great for managing your python installation.  Makes installing/upgrading/downgrading packages much, much easier, especially for things like scipy, which include compiled code under the hood.
- IPython/Jupyter notebooks are amazing. They allow you to keep all your documentation, scripts, and the plots generated in one place.  They're the perfect solution for keeping a digital lab notebook.
- GitHub is great. Collaborating via pull requests is _WAY_ easier than expected.
- Collaboration is great.  Got done in ~4 hours what would have easily taken 2+ days on my own.

# Reasons to attend the next hack day
(in no particular order)

1. Collaboration: Even if you are working on your own project, if you run into a problem the first step can be to ask if anyone can help rather than googling the issue. This generally leads to a much faster solution.

2. Side project completion: You can work on that little side project that you have been meaning to do forever but just can't find the time.

3. Learn what's out there: We come up with very similar ideas all the time, so it's very likely that someone else has already done what you need, or knows that there is already a tool that will save you a lot of time.


# Why weren't you at hack day?
Reasons we have heard, and why they might be silly.

- "I have to work on my paper/project." Great! Do that in a collaborative environment. Ask for help rewording something. Ask people how a figure looks. Maybe even gain a new collaborator who knows how to do your analysis in a better way.

- "I don't think I could help with a project." 
  1. Yes you can. Stop letting imposter syndrome get to you. You don't have to spend 3 hours writing code and submitting a pull request to help. You just have to be there at the right time when someone else asks "does anyone know what X means?"
  2. See "I have to work on my paper/project." Working alone is fine too, and doing so in a new and collaborative environment will probably help.

- "I have a meeting from 11-12 and a telecon from 2-3." As the name implies, Hack Day is a whole day thing, but you don't have to be there the entire time. Several attendees did this, in fact.