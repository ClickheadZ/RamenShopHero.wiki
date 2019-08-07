Yesterday and today I began working on the BGs for the game. I am using Photoshop. The bug was finally dealt with by clickhead earlier this afternoon -- Yay!

Warning and a lesson for future projects: Careful with prefabs, because references can be wonky to deal with. There's something of an issue with nested prefabs and instances of them as they are retrieved on run-time. We had to find a workaround and circumvent the active/inactive shenanigans and paradigm altogether. Sometimes, there are problems which are more easily dealt with by replacing the logic itself rather than trying to find the loop-hole inside the engine used. This is a case problem worth analyzing later on, but for now, we'll simply rejoice for having found an opportunity to optimize a part of the code and gotten rid of the problem all at once.

We've gone ahead and re-purposed the UI as well. A few days ago, I managed to get the scaling to work correctly for different ratios including for mobile and desktop scales.

We're running out of summer time and we're pretty eager to nail down the game to a working state so that we can focus on adding more in the content pipeline for the game.