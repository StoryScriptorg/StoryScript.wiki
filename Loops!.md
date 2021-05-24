At the time, StoryScript has Loops now! But It's a bit _weird._

## Loopfor Loop
Loopfor loop is a loop that will loop for a specified amount of times.

For example:

    loopfor 10 print ("ting") end

This will print `ting` 10 times.
And as you can see, You needed to put the `end` keyword at the end of the loop instruction.
### Using Multiple commands in a loop
It would be bad If we can only run 1 instruction in a loop. To include multiple commands, use `&&` as a Separator.

For example:

    loopfor 10 print ("ting") && print ("tong") end

This will print `ting` and `tong` 10 times.