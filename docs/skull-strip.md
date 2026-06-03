# Skull stripping all subjects

As we saw, `bet2` does not take long to run, so it will be fine to run
it for all the subjects in a single job.  To do this, we will use a
shell **for loop**.

In a for loop, you create a list of things, then for each item in that list
you do something.  So, a very simple example of using a for loop is this.

```
#/bin/bash

names="Frodo Sam"

for name in $names ; do
    echo "Hello, ${name}. Ready to go adventuring?"
done
```
