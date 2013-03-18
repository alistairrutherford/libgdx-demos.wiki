18-03-2013

Found and fixed a horrible bug in all the demos. I was iterating over a list which was then attempting to modify inside the loop. Schoolboy error!! I couldn't understand why all the view elements weren't getting removed when I  called the cleanup method.