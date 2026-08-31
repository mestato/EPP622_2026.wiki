Noble 2009
* How are you currently organizing your bioinformatic work? Have you had issues with finding important files or is it working well?
* Noble's core principle is that "someone unfamiliar with your project should be able to look at your computer files and understand in detail what you did and why," and he notes that most often that someone is you, six months from now. Think of a specific analysis you ran more than six months ago. Could you reproduce it today? What specifically would block you — missing data, missing code, missing parameters, or missing intent?
* One of my favorite parts of this is that it preserves chronological order of analyses. My lab uses a simplified version of this proposed structure, with a few extra features to preserve chronological order of analyses and the steps within those analyses:
<img width="922" height="525" alt="image" src="https://github.com/user-attachments/assets/1c27678c-5371-4d37-a21e-a5741be0ecd1" />

What does/would your preferred organization look like?

* How would this work with documentation? Like a wiki or lab notebook? Do you store your notes in the same place as your code and data?
* What is the value of version control? Is it important only for "code" or also for analyses performed on the command line?
* What is a README file?

Sandve 2013
* "Scientific papers commonly leave out experimental details essential for reproduction" - have you run into this?
* Have we developed the ‘‘culture of reproducibility’’ called for by this paper over 10 years ago? Why or why not?
* What do you think minimum standards should include?
* Which rules are going to be the most difficult to implement? Which are the most important? Are there any that are unnecessary or impossible in some cases?

Both
* Why do we care about reproducibility? 
* Reproducibility is not equal to correctness...
  * reproducible vs replicable vs robust vs generalizable - what is the difference?
* These papers are showing their age. What technologies are being used today to solve these problems?
* If some or all of your analysis code is now AI-generated, what are the new provenance obligations? Is "prompt + model version + date" necessary and/or sufficient? Does AI-assisted coding make this easier or more difficult?
* Sandve Rule 5 says archive all intermediate results. What is the downside to this and when is it safe not to do this? 
* Noble's lab notebook is external files that live in parallel to the driver script; Sandve Rule 9 suggests that results and interpretation must be tied back to the computation and output. How can this be done?