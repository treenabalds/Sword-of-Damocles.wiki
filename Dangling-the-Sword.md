# Hanoi Towers

## Background
This is a problem I encountered in my textbook on C, which I am learning on my own. It is, of course, the classic problem given to every computer science student at some point in their career. Usually, very early on. I am very, very early on in my learning. I found it rather difficult, and it was easier to do it iteratively rather than recursively. I am not sure why the writer of the textbook seemed to think it would be the other way around. No doubt he was right and I have not actually succeeded in doing the problem in either of the two possible ways. 

### The problem
Legend has it that in a temple in the Far East, priests are attempting to move a stack of discs from one peg to another. The initial stack had 64 discs threated onto one peg and arranged from bottom to top by decreasing size. The priests are attempting to move the stack from this peg to a second peg under the constraints that exactly one disc is moved at a time, and that at no time may a larger disc be placed above a smaller one. A third peg is available for temporarily holding the discs. Supposedly, the world will end when the priests complete their task, so there is little incentive for us to facilitate their efforts. 

<img src="https://github.com/user-attachments/assets/3bb173ea-b03d-42c8-a3a5-a811d72c3427"
width=75% height=75%>

### The Attempt at a Solution
    void hanoi(int n, int Peg1, int Peg2, int Peg3)
    {
        if (n == 1)
        {
            printf("%d to %d\n", Peg1, Peg3); 
        }
    
Because Peg3 is in the third (not 4th)slot of the parameters in the original function definition, the print statement will look at the new version of the function as given in its recursive form, check for that particular SLOT in which Peg3 was originally defined, and use as the value of Peg3, the value of whichever variable is currently stored at that slot in the recursive function? So the names aren't so much tied to the defined values in main as to the slot in which it is placed in the function definition?

    else 
    {
        hanoi(n - 1, Peg1, Peg3, Peg2); 
        printf("%d to %d\n", Peg1, Peg3);
    }

Since n = 3, this (n - 1 = 2) statement will "recurse" back into the function to get to n = 1. This flips back to Peg1 Peg2 Peg3 and then causes it to execute the base case with the Pegs in the same slot as the original function, printing "1 to 3". Then, it will unfurl back one to the n - 1 = 2 level, where Peg2 and Peg3 are flipped with respect to the original function. THIS is what causes the program to print 1 to 2 at the next level. But this time, it won't be executing the base case but the printf statement in the else section of the function.

}

    Indenting four spaces highlights the whole line like a block quote and not just the word, as with `. 



### It didn't fully work. (More soon.)


Deitel, Paul & Harvey Deitel. "C: How to Program with an Introduction to C++" 8th Edition. Pearson, 2016.