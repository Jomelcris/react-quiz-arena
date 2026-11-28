# React Quiz Arena: Answers

Name: (Basillote, Jomel Cris)
GitHub username: Jomelcris

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because React's StrictMode runs effects twice in development (mount, cleanup, mount again), so the fetch inside useEffect(..., []) fires two times.
Actually: I saw 2 requests for questions.json in the Network tab.
P2: B, because the file doesn't exist, so the fetch fails or the response can't be read as JSON. The code jumps to catch, which sets status to 'error', and the page shows "Could not load the questions."
Actually: The page showed "Could not load the questions." and the Console showed an error.
P3: C, because 'strat' is not a case in the reducer, so it falls into the default branch, which throws new Error('Unknown action: strat'). React runs the reducer while rendering, and nothing catches the error, so React unmounts the whole app and the page goes blank with the error in the Console.
Actually: After clicking Start, the page went blank and the Console showed the error "Unknown action: strat".
Actually: I clicked "A string of HTML". It turned red, "JSX that describes the UI" turned green, the other two faded, and the points stayed at 0 / 120.

P5:
P6:
P7:
P8:
P9:
P10:

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
Bug 2:
Bug 3:
Bug 4:
Bug 5: