## Behat tests
Currently the behat tests simply creates an instance on a course. For further testing it will need to either create some questions or have them as an asset. It may be possible to find inspiration either here
https://github.com/moodle/moodle/tree/master/mod/quiz/tests/behat
or from the fitures and import code for the gapfill question type here
https://github.com/marcusgreen/moodle-qtype_gapfill/tree/master/tests

## To Do
A warning where there are no questions available

Implement this feature request
https://github.com/marcusgreen/moodle-mod_qpractice/issues/6
Often students want to work their way through a bank however currently there is no function to just create a quiz of questions the student got wrong in that bank. Instead they have to do the whole bank again and all the questions they got right too.
A function to only give questions they got wrong will help the students revise/learn better
