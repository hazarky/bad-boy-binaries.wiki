# version one troubles
Hey everyone! Here is a brief summary of version one and its limitations.

## Inspiration
I was inspired to build this project from an episode of Lupin The Third Part 4. 
I wanted to make binaries that would have the victim completely unaware of their existence for the case studies class.

## Limitations
Version one of this project only had:
- ssh
- passwd 
- sudo

But the only truely working malicious binaries was sudo and passwd because other binaries in the environment uses these binaries (binary to sub-binary relationships). 
In version 2, I made more improvements like:
- make sudo binary more realistic
- introducing a new malicious rm binary
- cleaning up known bugs

## The Final Form
![final-form](https://github.com/hazarky/bad-boy-binaries/blob/main/img/final_form.jpg)

The final form of these binaries is to inject my malicious code into the actual binaries developed by the developers themselves.
From there it will be a lot more difficult from identifying if they are malicious or not.

The final form will allow me to work on hash manipulation and other techniques that prevent malware analysis. 