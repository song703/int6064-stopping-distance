# Individual Teaching Module: How far does a car travel before it stops?

SONG Yutang (11751056) · INT6064 Individual Teaching Module

## 1. Context

| Item | Choice |
| --- | --- |
| Learners | Hong Kong Secondary 3 (about 14–15), who have used Scratch and seen a few lines of Python. |
| Length | Two lessons, 40 minutes each. One computer per pair, Google Colab in a browser (no installation). |
| STEM link | Science: speed, reaction time, friction, free fall (ruler drop). Mathematics: unit conversion, substitution into formulas, squares, reading a graph. |
| Authentic problem | A child steps onto the road 25 m ahead of a car. At what speed can the driver still stop? What speed limit would you recommend outside a school? |
| CT focus | Decomposition (thinking + braking), abstraction (a function with parameters), debugging (a planted unit bug), algorithms and loops (a table of speeds), pattern recognition (double speed, four times the braking distance), evaluation (questioning the model's assumptions). |

How it differs from the group project: the group sequence used a custom block-like language on a 3D circuit for S2–3. This module uses real Python, a measured class data set, and a mathematical model that students judge. The road-safety theme continues, but the platform, the CT emphasis (debugging and model evaluation), and the age group are different.

## 2. Learning objectives

By the end of Lesson 2, students can:

1. Split stopping distance into thinking distance and braking distance and state the unit of each part.
2. Find and fix a unit error (km/h used as m/s) in a function that runs without an error message.
3. Use a `for` loop to compute stopping distances for a list of speeds, and describe the pattern when speed doubles.
4. Use an `if … else` rule to decide SAFE / NOT SAFE for a 25 m gap.
5. Name one assumption in the model and explain how changing it changes the decision.

## 3. Why Python in Colab

Scratch would hide the formula behind blocks and has no simple way to plot two lines. A full Python course is not needed either: every task starts from working code and asks students to change, fix, or extend a few lines. Colab runs in a school browser, saves to a Google account, and draws the graph with one command. The formulas students already meet in Science can be typed almost as written (`v ** 2 / (2 * mu * g)`), so the code is close to the mathematics.

## 4. Lesson sequence

### Lesson 1 (40 min): From ruler drop to a function

| Time | Activity | CT / STEM | Formative check |
| --- | --- | --- | --- |
| 0–5 | Hook: photo of a school crossing. "The car is at 50 km/h. How many metres does it need to stop?" Students write a guess on a sticky note. | Prediction | Guesses posted on the board, kept for Lesson 2. |
| 5–15 | **Unplugged.** Ruler-drop test in pairs, five catches each, record cm. Teacher shows `d = ½gt²` and turns the distance into a time. | Data collection, Science | Each pair has five numbers in the table. |
| 15–22 | Decomposition on the board: what happens before the brake, what happens after. Introduce the two formulas and units. | Decomposition | Exit question on mini-whiteboards: "Which part depends on the driver? Which on the road?" |
| 22–35 | Colab: run the ruler cell with own data. Task 1: predict, run the buggy function, get 192 m. Pairs find the bug (speed not converted to m/s). | Debugging, abstraction | Pair says what the bug was and gets about 17 m after fixing it. |
| 35–40 | Compare 17 m with the sticky-note guesses. | Evaluation | Show of hands: guess too high, too low. |

### Lesson 2 (40 min): Loops, a graph, and a decision

| Time | Activity | CT / STEM | Formative check |
| --- | --- | --- | --- |
| 0–5 | Recap: "Why did the first function say 192 m?" | Debugging recall | Cold call two pairs. |
| 5–15 | Task 2: loop over speeds, print the table. Compare braking only at 30 and 60 km/h. | Loops, pattern recognition | Pair states "about four times" and links it to `v²`. |
| 15–22 | Task 3: plot dry vs wet. Where does the gap grow fastest? | Mathematics: graph reading | One sentence on the graph. |
| 22–32 | Task 4: `if d < gap` rule for a 25 m gap on a wet road. Recommend a school speed limit. | Conditionals, decision | With the ruler reaction time, 30 and 40 km/h are SAFE. |
| 32–38 | Evaluate: change `t_reaction` from about 0.2 s to 1.5 s and rerun. Only 30 km/h stays SAFE. Discuss why a ruler test underestimates driving reaction time. | Evaluation of model assumptions | Exit ticket: one missing factor and its effect. |
| 38–40 | Plenary: link to Hong Kong's school-zone and urban speed limits. | STEM in society | — |

## 5. Scaffolding and differentiation

- **Support:** all code cells already run; the student changes numbers or adds one line. A printed card with the two formulas and the km/h ÷ 3.6 rule. Pairs mix a stronger and a less confident typist.
- **Extension:** add a third line for icy roads (mu ≈ 0.1); compute the highest safe speed with a `while` loop that increases speed by 1 km/h until NOT SAFE; plot thinking and braking distance as separate lines.
- **Language:** key words (reaction, braking, friction, assumption) given in English and Chinese on the formula card.

## 6. Expected student work

| Task | Meets the objective | Does not |
| --- | --- | --- |
| 1 | Fixes with `/ 3.6` and explains "the formula needs m/s" | Changes 0.7 or deletes the thinking part until the number "looks right" |
| 2 | Table printed by a loop; says braking distance is about 4× when speed doubles | Says "2×" or copies the function call seven times |
| 4 | `if … else` with the correct comparison; recommendation cites a number | Prints SAFE for every speed (comparison reversed) |
| Exit | Names a factor (tired driver, downhill, worn tyres, phone use) and its direction | "The model is wrong" with no reason |

## 7. Common misconceptions and teacher responses

| What students do | Why | Response |
| --- | --- | --- |
| Trust 192 m because "the computer calculated it" | No error message, so the code must be right | Ask them to compare with the length of the school field. A running program is not a correct program. |
| Think doubling speed doubles stopping distance | Linear thinking | Print braking only at 30 and 60 km/h; point at the `** 2`. |
| `if d > gap: print("SAFE")` | Reads "bigger is better" | Ask: "Does the car stop before or after the child?" |
| Use the 0.2 s ruler time as a real driving time | The number is their own, so it feels true | The retest cell: 1.5 s changes the recommendation. That is the evaluation point of the lesson. |
| Forget to rerun cells from the top | Colab keeps old values | Teach Runtime → Run all when results look strange. |

## 8. Short descriptive paragraph (for the submission, about 230 words)

This artefact is a two-lesson Google Colab notebook for Hong Kong Secondary 3 students who have used Scratch and seen a little Python. It asks an authentic road-safety question: a child steps onto the road 25 m ahead of a car, so at what speed can the driver still stop, and what limit should apply outside a school? Students first measure their own reaction time with a ruler-drop test and convert the falling distance into seconds using d = ½gt². In the notebook they split stopping distance into thinking distance and braking distance (decomposition), use a function with speed, reaction time and road grip as parameters (abstraction), and fix a planted bug where km/h is used as m/s, which gives a believable but wrong 192 m (debugging). A loop produces a table of speeds, and students notice that doubling the speed roughly quadruples the braking distance (pattern recognition). A graph compares dry and wet roads, and an if–else rule labels each speed SAFE or NOT SAFE. The last step is evaluation: replacing the 0.2 s ruler time with a more realistic 1.5 s driving reaction time changes the recommended limit from 40 to 30 km/h. A teacher solution notebook and these notes are included. Known limits: friction values and the 1.5 s reaction time are simplified assumptions, and the model ignores slopes, tyre wear and vehicle mass.

## 9. Slide deck outline (PPT, about 10 slides)

1. Title, name, student ID, S3, Python in Colab, 2 × 40 min
2. The question: a child 25 m ahead (photo + sticky-note guess)
3. Learners, curriculum links (S3 Science: motion; Mathematics: formulas and graphs), why this matters
4. Learning objectives mapped to CT concepts
5. Why Python in Colab (vs Scratch, vs a full Python unit)
6. Lesson 1 flow: ruler drop → decomposition → buggy function (screenshot of 192 m vs 16.8 m)
7. Lesson 2 flow: loop table → graph (`stopping_distance_plot.png`) → if–else decision
8. The evaluation moment: 0.2 s vs 1.5 s changes the limit from 40 to 30 km/h
9. Scaffolding, differentiation, formative checks
10. Misconceptions, limitations, what I would change next time

## 10. Three-minute video script (key segment: the debugging moment)

**0:00–0:20** "Hello, I am Song Yutang. This module is for Secondary 3. Students use Python in Colab to answer a real question: if a child steps onto the road 25 metres ahead, how fast can a car go and still stop?"

**0:20–0:50** "Lesson 1 starts without a computer. Pairs drop a ruler and catch it. From the distance it fell, d equals one half g t squared, they work out their reaction time, usually about 0.2 seconds. Then we split stopping distance into two parts: thinking distance and braking distance."

**0:50–1:40** (screen share) "Here is the key moment. I give students a function that runs without any error. I ask them to predict first: how far for 50 km/h? Then they run it. It says 192 metres, longer than a football pitch. The code works, but the answer is wrong. Pairs have to find out why. The bug is here: the speed is still in kilometres per hour, but the formula needs metres per second. Divide by 3.6 and the answer is about 17 metres. This teaches that a running program is not always a correct one, and it connects debugging to units in Science."

**1:40–2:20** "In Lesson 2 they loop over seven speeds instead of copying the line seven times. They see that 60 km/h needs four times the braking distance of 30, because speed is squared. They plot dry and wet roads, then write an if–else rule for the 25 metre gap."

**2:20–2:50** "The last step is evaluation. With their ruler reaction time, 40 km/h looks safe. But a real driver needs to notice, decide and move a foot, so we change the reaction time to 1.5 seconds. Now only 30 km/h is safe. Students see that a model's answer depends on its assumptions."

**2:50–3:00** "So the module builds decomposition, abstraction, debugging, loops and evaluation inside a road-safety problem. Thank you."
