Welcome to the wiki page for the withcode moodle activity module.
![Writing code](https://user-images.githubusercontent.com/760604/34080002-95be5aaa-e32f-11e7-9c05-3843673c5ce8.png)

This module is designed for teachers to be able to create interactive python programming activities that students can learn from and get instant feedback on their attempts.

There are some excellent alternative plugins that allow code in a variety of different languages to be run on a moodle server. These are brilliant, but can be cumbersome to set up and use as they require a secure jail server sandbox within which the student code is given restricted privileges to run.

This plugin takes a different approach by interpreting all python code in javascript and executing it on the client side so there's no risk of the performance or security of the moodle server being compromised.

This means (in theory!) that a large number of students can all test their code simultaneously, whilst still keeping the moodle server responsive - able to provide instant feedback to both teacher and student.

This plugin is still in the development phase and comes without any promise of completeness, correctness or support. If you're interested in contributing to the project or have any ideas / suggestions on how to improve it, I'd love to hear from you.

# History
This plugin is designed and maintained by P. Dring who's currently Head of Computing at Fulford School in York. Back in 2015, I wanted a way of sharing python code with my computing students so that they could refer to it, run it, edit it, adapt it, fix it and share it without requiring any login details or software downloads. That led to a team of students helping to design and test create.withcode.uk which uses Skulpt to interpret and run python code in a web browser.

After a couple of years of development, the next stage was to integrate assignments and self-marking tests so that teachers could track the progress of students and students could get instant feedback on the correctness of their code.

The distinctive feature of create.withcode.uk is that you don't need any login details to use it but that would make it of limited use for tracking the efforts of specific individual students. That's why I've been working on this moodle plugin.

# Mentality
I've found that when learning to code, there are three types of activity that are the most helpful for teachers and students:
- Try it: You're given working code that demonstrates a concept.
- Debug it: You're given broken code that deliberately contains bugs which need to be found and fixed.
- Extend it: You're given a starting point and and an idea for an open ended project to show off your skills and understanding

I've designed this plugin around these three stages so that each programming activity has all three aspects. This should encourage differentiation and make sure that the pedagogy of learning to program isn't forgotten amidst all of the syntax.

# User guide
Whilst the plugin is still under development, I'll try to document how to use it as best as I can here:

## Teacher guide:
- [[How to create a new python activity]]
- [[How to track students' progress]]

## Student guide
- [[How to write and run code]]