# HCI 101 Human-Computer Interaction — Finals

> Covers: Cognition & Mental Models (mental model, attention, perception, memory, learning and reasoning) · Norman's Action Cycle & the Gulfs of Execution and Evaluation · GOMS · Hierarchical Task Analysis (HTA) · Keystroke-Level Model (KLM) · Fitts's Law · Communication & Collaboration (face-to-face, synchronous, asynchronous, quoted reply, pinned summary, shared pointer, anchored comment, guided practice) · Applying them to a Team Prototype · The Two Short Essays · 10 Practice Questions

> **How to use this:** The exam follows the **HCI101 Final Exam Review Guide**, so this reviewer follows it too. Each concept has **① the guide's definition → ② what to look for in a scenario → ③ traps (⚠️)**. The **KLM** and **Fitts's law** problems are worked step by step and marked **📌**, because you must **show the calculation** on the exam. Section 8 gives **fill-in templates** for both essays, and Section 9 has the guide's **10 practice questions** with model answers. The midterm topics (design process, software life cycle, design rules, evaluation) are **not** re-taught here. Section 10 only points to where they connect. Items marked **(added)** aren't in the course materials. One mixed **Quick Check** quiz is at the very end.

---

## 1. Cognition and Mental Models

These are the thinking skills a user brings to an interface. On the exam you get a **short scenario** and must name the concept.

### The Five Concepts

| Concept | Guide definition | What to look for in a scenario |
|---|---|---|
| **Mental model** | What the user **believes** about **how the system works** | The user **expects** something to happen. *A student expects a **cart icon** to open a list of chosen items.* |
| **Attention** | **Focusing** on relevant information | Something important is **among many things**. *Spotting a **warning among several messages**.* |
| **Perception** | **Noticing or recognizing** what is displayed | The user **sees / recognizes** something on screen. *Recognizing a **magnifying glass icon**.* |
| **Memory** | **Keeping or retrieving** information | The user must **remember** something. *Recalling a **code from another screen**.* |
| **Learning** | Builds **skill through experience** | The user gets **better over time** with practice |
| **Reasoning** | Uses **available information** to **draw a conclusion** or decide what to do | The user **figures something out** from clues on screen |

> 🔑 **Memory fix from the guide:** if users must remember something from another screen, **display it again** where it is needed. This **reduces memory demand**.

### More Scenarios (added)

| Scenario | Concept |
|---|---|
| A user taps a **star icon** expecting it to **bookmark** the page | **Mental model** |
| A user thinks a **trash icon** deletes forever, but the app actually moves files to a Recycle Bin | **Mental model** (the belief doesn't match the system) |
| A red "Payment failed" notice is buried among **10 promo banners**, so the user misses it | **Attention** |
| A user **notices** the small gray "Saved" text in the corner | **Perception** |
| A student must type an **access code shown two screens earlier** | **Memory** |
| After a month of using the portal, a student finds **Submit** without searching | **Learning** |
| The **Submit** button is grayed out, so the user concludes a **required field is still empty** | **Reasoning** |

> ⚠️ **Mental model vs Perception:** *recognizing* an icon (seeing a magnifying glass and knowing it is an icon for search) is **perception**. *Expecting* what something will **do** or how the system **works** ("the star will bookmark this") is a **mental model**. Look for the words **expects / believes / assumes**.

> ⚠️ **Attention vs Perception:** attention is about **focusing on the relevant thing among many**. Perception is about **noticing or recognizing** what is shown. If the scenario stresses "**among several messages**," answer **attention**.

> ⚠️ **Learning vs Reasoning:** learning = **skill over time** (experience). Reasoning = **a conclusion right now** from available information.

---

## 2. Norman's Action Cycle and the Two Gulfs

### The 7 Stages (memorize the order)

```
1. Form a goal
2. Form an intention
3. Specify the action
4. Execute the action
5. Perceive the system state
6. Interpret the state
7. Evaluate the outcome against the goal
```

> 🔑 **Two halves (added):** stages **2–4** are the **doing** side (execution). Stages **5–7** are the **checking** side (evaluation). Stage 1 (the goal) starts the cycle, and stage 7 compares the result back to that goal.

> **Memory trick (added):** **G**ood **I**deas **S**tart **E**asy, **P**lease **I**nterpret **E**verything = **G**oal, **I**ntention, **S**pecify, **E**xecute, **P**erceive, **I**nterpret, **E**valuate.

### The Guide's Example (📌 likely exam item)

After uploading a report, the user:

| What the user does | Stage |
|---|---|
| **Notices** "Upload complete" | **Perceive** the system state |
| **Understands** that the file reached the system | **Interpret** the state |
| **Checks** whether the assignment itself was submitted | **Evaluate** the outcome against the goal |

> ⚠️ Order matters: **perception → interpretation → evaluation**. "Upload complete" only tells the user the **file** arrived. The **goal** was to **submit the assignment**, so the user still has to evaluate.

### Gulf of Execution vs Gulf of Evaluation

| | Gulf of Execution | Gulf of Evaluation |
|---|---|---|
| **Question** | Can users **figure out what action to take**? | Can users **tell what happened** and whether it **met their goal**? |
| **When** | **Before / during** the action | **After** the action |
| **What helps** | **Clear labels** and **visible controls** help users choose and perform the intended action | **Specific feedback** helps users interpret the outcome |
| **Scenario clue** | "Users don't know **which button** to press" | "Users can't tell **if it worked**" |

> **Memory trick (added):** **Ex**ecution = getting your intention **out** into the system. **Eval**uation = getting the system's state **back** into your head.

### Gulf Scenarios

| Scenario | Gulf | Fix |
|---|---|---|
| A button labeled **"Next"** actually **finalizes** a topic reservation, so students can't predict it | **Execution** | Rename it **"Confirm Topic Reservation"** |
| After clicking, students land on the dashboard with **no status** | **Evaluation** | Show **"Topic reserved"** with the topic name |
| The password setting is hidden inside an **unlabeled ⋮ menu** (added) | **Execution** | Add a visible **"Change password"** link in Settings |
| A user clicks **Save** and nothing visible changes, so they click 5 more times (added) | **Evaluation** | Show **"Saved at 3:42 PM"** |
| An upload shows **"Error"** with no reason (added) | **Evaluation** | Say **what** failed and **why**: "File is over 25 MB" |

### How to Test Outcome Feedback

> 🔑 Ask users **what happened after acting** and **which on-screen evidence supports their answer**. If they can't point to evidence on the screen, the gulf of evaluation is still wide.

---

## 3. GOMS and Hierarchical Task Analysis (HTA)

Both are **task models**: they describe how a user does a task.

### GOMS

| Part | Guide definition | Find-a-record example |
|---|---|---|
| **G**oal | **What the user wants to achieve** | Find a record |
| **O**perators | **Basic actions** such as **clicks or keystrokes** | Click, type a digit |
| **M**ethods | **Sequences of operators** | ① Search by record number · ② Browse by year |
| **S**election rules | **Conditions for choosing** methods | **Search by number when it is known. Otherwise, browse by year.** |

> 🔑 A selection rule is usually an **if / otherwise** sentence. It chooses **between methods**.

**Library book example (practice Q3):**
- **Goal:** locate the book
- **Operator:** type a character (or press a key / click)
- **Methods:** scan the barcode · search by title
- **Selection rule:** **scan if the barcode is available. Otherwise, search by title.**

**Own example (added): sending a file to a classmate**
- **Goal:** send the file · **Operators:** click, drag, type · **Methods:** ① drag the file into the chat · ② click the paperclip and browse · **Selection rule:** drag if the file is already open in a folder; otherwise use the paperclip.

> ⚠️ **Operator vs Method:** an operator is **one basic action** (one click). A method is a **sequence** of operators (a whole way of doing the task).

### Hierarchical Task Analysis (HTA)

- Break a **goal** into **smaller subgoals**.
- A **plan** states **which steps happen, in what order, and under what conditions**.

**Guide example: reserve a room**

```
0. Reserve a room
   1. Select a date
   2. Review the available slots
   3. Confirm the reservation

Plan 0: Do 1, then 2.
        If no slot fits, go back to 1 (choose another date) and do 2 again.
        Do 3 once a suitable slot is selected.
```

> The numbered tree and "Plan 0" layout are the usual way to write HTA **(added)**. On the exam, a clear sentence plan like the guide's is enough.

> 🔑 A good plan always covers: **the normal order**, **the condition** (what if it fails?), **the repeat**, and **when to finish**.

> ⚠️ **GOMS selection rule vs HTA plan:** a selection rule picks **which method** to use. An HTA plan gives the **order and conditions** of the subgoals (including repeats).

---

## 4. Keystroke-Level Model (KLM)

KLM **estimates how long a practiced user takes to perform a routine task**.

> 🔑 **The rule:** **multiply each operator's time by its count and add** the times for the method.

| Operator | Meaning | Example (added) |
|---|---|---|
| **K** | **Keystroke or button press** | Typing one letter, one mouse click |
| **P** | **Pointing** to a target | Moving the cursor onto a button |
| **H** | Moving the **hand between input devices** | Hand from mouse to keyboard |
| **M** | **Mental preparation** | Deciding what to do next |
| **R** | **System response time** when the user **must wait** | Waiting for a page to load |

> **Memory trick (added):** **K**ey, **P**oint, **H**and (**H**oming), **M**ind, **R**esponse.

> ⚠️ **2K means two keystrokes**, so it is **2 × K**, not K. Only include **R** when the user **must wait**. "No wait" means **no R**.

### 📌 Worked Example 1 (from the guide)

**Times:** M = 1.2 s · P = 0.8 s · K = 0.2 s · H = 0.4 s · R = 0.3 s

**Method A = M + P + 2K + R**

| Operator | Count | Time each | Subtotal |
|---|---|---|---|
| M | 1 | 1.2 | 1.2 |
| P | 1 | 0.8 | 0.8 |
| K | 2 | 0.2 | 0.4 |
| R | 1 | 0.3 | 0.3 |
| | | **Total** | **2.7 s** |

**Method B = M + H + 2K**

| Operator | Count | Time each | Subtotal |
|---|---|---|---|
| M | 1 | 1.2 | 1.2 |
| H | 1 | 0.4 | 0.4 |
| K | 2 | 0.2 | 0.4 |
| | | **Total** | **2.0 s** |

**Compare:** 2.7 − 2.0 = 0.7 → **Method B is faster by 0.7 s.**

### 📌 Worked Example 2 (practice Q4)

**Times:** M = 1.0 s · P = 0.7 s · K = 0.2 s · H = 0.3 s · R = 0.4 s

1. **First method = M + P + 2K + R** = 1.0 + 0.7 + 2(0.2) + 0.4 = 1.0 + 0.7 + 0.4 + 0.4 = **2.5 s**
2. **Second method = M + H + 3K** (no wait, so no R) = 1.0 + 0.3 + 3(0.2) = 1.0 + 0.3 + 0.6 = **1.9 s**
3. **Compare:** 2.5 − 1.9 = **0.6 s**

> **Answer:** the **second method is faster by 0.6 s.**

### Extra Practice (added)

Use the guide's times (M = 1.2, P = 0.8, K = 0.2, H = 0.4, R = 0.3).

| Method | Work | Total |
|---|---|---|
| M + 4K (type a 4-digit PIN) | 1.2 + 4(0.2) = 1.2 + 0.8 | **2.0 s** |
| M + P + K (click one button) | 1.2 + 0.8 + 0.2 | **2.2 s** |
| M + 3K (keyboard shortcut) | 1.2 + 3(0.2) = 1.2 + 0.6 | **1.8 s** |
| H + M + P + K + R | 0.4 + 1.2 + 0.8 + 0.2 + 0.3 | **2.9 s** |
| 2M + 3P + 3K | 2(1.2) + 3(0.8) + 3(0.2) = 2.4 + 2.4 + 0.6 | **5.4 s** |

> Shortcut (1.8 s) vs clicking a button (2.2 s): the shortcut is **faster by 0.4 s**.

> **How to show your work:** ① write the formula, ② substitute the numbers with counts, ③ add, ④ subtract to compare, ⑤ write a sentence: "Method __ is faster by __ s."

---

## 5. Fitts's Law

> 🔑 Holding other conditions constant, targets are generally **faster to select** when they are **closer** (smaller **D**istance) or have a **larger selectable width** (**W**) **in the direction of movement**.

When **both D and W change**, compare **D ÷ W** under equivalent conditions.

> 🔑 **Smaller D/W = predicted faster.** Bigger D/W = predicted slower.

> The full Fitts's law formula uses a logarithm, ID = log₂(2D/W) **(added)**. Because it grows whenever D/W grows, comparing **D/W** gives the same answer. For this course, **just compare D/W**.

### 📌 Worked Example 1 (from the guide)

| Target | D | W | D/W |
|---|---|---|---|
| Button A | 150 px | 50 px | 150 ÷ 50 = **3** |
| Button B | 100 px | 25 px | 100 ÷ 25 = **4** |

3 < 4 → **Button A is predicted to be faster to select.**

> ⚠️ Button A is **farther** (150 vs 100), but it is **twice as wide**, so it still wins. Never compare D alone when W is different.

### 📌 Worked Example 2 (practice Q5)

| Target | D | W | D/W |
|---|---|---|---|
| A | 144 px | 48 px | 144 ÷ 48 = **3** |
| B | 100 px | 20 px | 100 ÷ 20 = **5** |

3 < 5 → **Target A is predicted to be faster.**

### Extra Practice (added)

| A (D, W) | A's D/W | B (D, W) | B's D/W | Faster |
|---|---|---|---|---|
| 200, 40 | 5 | 120, 40 | 3 | **B** (same width, closer) |
| 300, 100 | 3 | 300, 50 | 6 | **A** (same distance, wider) |
| 240, 60 | 4 | 90, 15 | 6 | **A** (even though farther) |
| 180, 30 | 6 | 160, 40 | 4 | **B** |
| 120, 40 | 3 | 90, 30 | 3 | **About the same** |

**Design use:** to make an important button (like **Submit**) faster to hit, make it **wider** and place it **closer** to where the user's pointer or thumb already is. Doubling W from 20 to 40 px at D = 160 px cuts D/W from **8 to 4**.

---

## 6. Communication and Collaboration

| Concept or feature | When it helps (guide) | Scenario |
|---|---|---|
| **Face-to-face discussion** | **Immediate clarification** using **speech and cues** such as **pointing, gestures, or facial expressions** | Two teammates at one laptop; one points at the screen and says "this one" |
| **Synchronous text** | **Live chat** when participants are **available at the same time** and need **quick responses** | Everyone is online at 8 p.m. and needs to agree on a color fast |
| **Asynchronous communication** | **Email or discussion posts** when teammates work on **different schedules** and need **time to reply** | One teammate works nights, another has morning classes |
| **Collaboration** | Teammates **coordinate their work toward a shared goal**, such as **revising and testing a prototype** | The team splits screens to fix and retests the prototype together |
| **Quoted reply** | **Links a reply to the specific message** it answers | In a busy chat, Ana quotes "Should we drop the splash screen?" and replies "Yes" |
| **Pinned summary** | Makes an **agreed decision easy for the team to find later** | After a long thread, the leader pins "Final: use v3, blue theme" at the top |
| **Shared pointer** | Shows **which control someone is referring to** during a **live** discussion | During a call, the presenter's cursor highlights the exact icon |
| **Anchored comment** | Keeps **feedback attached to the exact screen or control** in the **current version** | A comment pinned on the "Accessible Entrance" button in Campus Map v3 |
| **Guided practice** | Helps teammates **learn an unfamiliar feature**, such as **screen sharing**. A **short help guide** supports **later use** | A teammate walks a classmate through screen sharing once, then sends a 5-step guide |

> 🔑 **Live vs later:** **shared pointer** = during the call (live). **Anchored comment** = stays on the exact spot so someone can find it **later**. Practice Q8 uses **both**.

> ⚠️ **Quoted reply vs Anchored comment:** a quoted reply is tied to a **message**. An anchored comment is tied to a **screen or control** in the design.

> ⚠️ **Pinned summary vs Anchored comment:** a pinned summary keeps a **team decision** easy to find. An anchored comment keeps **feedback on one exact place** in the prototype.

> ⚠️ **Synchronous vs Asynchronous:** **syn** = **same time** (live chat, calls). **A**synchronous = **not** at the same time (email, posts).

---

## 7. Applying the Concepts to a Team Prototype

The guide gives three moves:

| Problem | What to do |
|---|---|
| A short message sounds **ambiguous** (e.g. "Okay") | **Ask the sender to clarify** what they **agree with** or what **concerns** they have |
| A change is **disputed**, or there are **multiple file versions** | Use a **brief live discussion** to **settle the change** and **confirm which file version** the team will use |
| Some teammates were **absent** | Share a **written decision** with the **current version, affected screen or control, required revision, owner, and deadline** so they can act |

> 🔑 **The 5 parts of a written decision:** **V**ersion · **S**creen/control · **R**evision · **O**wner · **D**eadline.
> **Memory trick (added):** **V**ery **S**mart **R**eviewers **O**wn **D**eadlines.

> **Example of an explicit confirmation question (practice Q7):** "Do you approve this change, or should we revise it first?"

> ⚠️ "Okay" is **not** approval. Never **assume** a decision. Ask for **explicit confirmation**.

---

## 8. Writing the Two Short Essays

> The guide says **"Answer in your own words."** Write **one short paragraph** per essay. Clear and specific beats long.

### Essay Type 1: Usability Scenario (the two gulfs)

**Checklist from the guide:**
1. **Name each gulf** (execution AND evaluation).
2. **Connect** each one to the problem **before** (execution) or **after** (evaluation) the action.
3. Propose **one specific change** for each.
4. **Explain how** each change helps.

**Fill-in template**

> The **[unclear label / hidden control]** creates a **gulf of execution** because, **before** acting, users cannot tell **[which action does what they want]**. Change it to **[specific new label / visible control]** so users can **[predict the result before they click]**. The **[missing / vague feedback]** creates a **gulf of evaluation** because, **after** acting, users cannot tell **[whether it worked]**. Show **[specific message with details]** so users can **[verify the outcome matches their goal]**.

**📌 Sample essay (guide, practice Q9):**
> The vague "Next" label creates a gulf of execution because students cannot predict which action will finalize their reservation. Rename the button "Confirm Topic Reservation" so its effect is clear before they click. The dashboard creates a gulf of evaluation because students cannot tell whether the reservation succeeded. Show "Topic reserved" with the topic name after confirmation so students can verify the result.

**Another sample (added):** *A library app has an unlabeled arrow icon to renew a book. After tapping it, the screen does not change.*
> The unlabeled arrow icon creates a gulf of execution because users cannot tell which control renews their book before they act. Replace it with a button labeled "Renew Book" so the action is clear. The unchanged screen creates a gulf of evaluation because users cannot tell whether the renewal worked. Show "Renewed. New due date: March 14" so users can check that the result matches their goal.

> ⚠️ Common mistakes: naming only **one** gulf; vague fixes like "make it better" or "improve the UI"; forgetting to say **how** the fix helps.

### Essay Type 2: Team Revision Scenario

**Checklist from the guide:**
1. Explain **what the live meeting should settle** and **why**.
2. Include a **short follow-up message** with **version, screen, revision, owner, deadline**.
3. **Name the feature** that ties feedback to the exact place being revised (**anchored comment**).

**Fill-in template**

> I would use a short live meeting to **[compare the copies / settle the disputed change]** and agree on **one working version and one revision**, so **[everyone edits the same file]**. My follow-up would say: "Please use **[Project] v[N]**. On the **[Screen name]** screen, **[specific revision]**. **[Owner]** will make the revision by **[day, time]**." I would **anchor a comment** to **[the exact control]** in **v[N]** so **[the absent teammate]** can find it.

**📌 Sample essay (guide, practice Q10):**
> I would use the meeting to compare the two copies and agree on one working version and one revision so everyone edits the same file. My follow-up would say, "Please use Campus Map v3. On the Building Details screen, move the Accessible Entrance button above the map. Sam will make the revision by Friday at 5 p.m." I would anchor a comment to the Accessible Entrance button in v3 so the teammate who missed the meeting can find it.

**Another sample (added):** *Two teammates disagree about the color of the Pay button in a canteen ordering prototype. One teammate was absent.*
> I would use a short live meeting to settle the disputed color and confirm that everyone works on the same file, because chatting back and forth could leave two versions again. My follow-up would say, "Please use Canteen App v2. On the Checkout screen, change the Pay button to dark green. Mia will make the revision by Wednesday at 3 p.m." I would anchor a comment to the Pay button in v2 so the absent teammate sees exactly where the change applies.

> ⚠️ Check your follow-up message has **all five**: version · screen · revision · owner · deadline. Missing even one (usually the **deadline** or **owner**) loses points.

---

## 9. Practice Questions with Model Answers (📌 from the guide)

> 📌 These are the guide's own practice questions. Expect the exam to look like these.

**1. A user expects a star icon to bookmark a page. Which HCI concept describes this expectation?**
> **Mental model.** The user has an expectation (belief) about what the star does.

**2. A student must remember an access code shown two screens earlier. Which cognitive skill is taxed, and what design change would help?**
> **Memory.** Carry the access code forward and **display it where it is needed**, so the student doesn't have to remember it.

**3. A student can locate a library book by scanning its barcode or typing its title. Identify a goal, an operator, the two methods, and a selection rule.**
> **Goal:** locate the book. **Operator:** type a character. **Methods:** scan the barcode, or search by title. **Selection rule:** scan if the barcode is available; otherwise, search by title.

**4. A routine method uses M + P + 2K + R. Another uses M + H + 3K with no wait. Use M = 1.0 s, P = 0.7 s, K = 0.2 s, H = 0.3 s, R = 0.4 s. Which method is faster and by how much?**
> First = 1.0 + 0.7 + 2(0.2) + 0.4 = **2.5 s**. Second = 1.0 + 0.3 + 3(0.2) = **1.9 s**. 2.5 − 1.9 = 0.6. The **second method is faster by 0.6 s**.

**5. Target A is 144 px away and 48 px wide. Target B is 100 px away and 20 px wide. Which is predicted to be faster under equivalent conditions?**
> A: 144 ÷ 48 = **3**. B: 100 ÷ 20 = **5**. A has the smaller D/W, so **A is predicted to be faster**.

**6. To book an adviser, students choose a date and time, review the details, and confirm. If the time becomes unavailable, they must select another time and review again. Write the HTA plan.**
> Choose a date and time, then review the details. **If** the selected time becomes unavailable, choose another time and **repeat the review**. **Confirm once** the slot is available and the details are correct.

**7. A teammate reads "Okay" in a project chat and assumes a design change was approved. What should the team do to verify the decision?**
> **Ask for explicit confirmation**, such as: "Do you approve this change, or should we revise it first?"

**8. What feature would identify a particular icon during a live call? What feature would let a teammate who missed the call find the same icon later?**
> Use a **shared pointer** during the call. **Anchor a comment** to the exact icon in the **current version** for later reference.

**9. (Essay)** "Next" button finalizes a topic reservation; afterward, the dashboard shows no status. → See the **sample essay in Section 8, Type 1**.

**10. (Essay)** Two teammates updated different copies of the campus map prototype; a third missed the discussion. → See the **sample essay in Section 8, Type 2**.

---

## 10. Links to the Midterm Readings

> The **HCI Reviewer**, **Part 1 (Design and the Software Process)**, and **Part 2 (HCI in the Software Process)** are already covered in full in the **HCI101 Midterm** reviewer (Sections 3 and 4). They don't teach the finals concepts directly. The links below are study aids **(added)**.

| Finals concept | Where it connects in the midterm |
|---|---|
| Perception, attention, memory | Golden rule: **understand people** (Part 1). Human factors and the **cognitive paradigm** (Midterm §1–2) |
| Mental model | **System image**: good design makes the **user's model** match the **designer's model** (Midterm §2) |
| Memory fix (show the code again) | Shneiderman rule 8: **reduce short-term memory load** (Midterm §5) |
| Gulf of execution | **Signifiers**, clear labels, **visible** controls, **mapping** (Midterm §2) |
| Gulf of evaluation | **Feedback** principle and **observability** (Midterm §2, §5) |
| GOMS / KLM | **Model-based evaluation** using GOMS (Midterm §7). KLM measures **time**, which fits ISO 9241 **efficiency** (Part 2) |
| HTA | Requirements can be written as **task analysis** (Part 2, requirements specification) |
| Team prototype, revising and testing | **Prototyping and iteration**: create → test → find problems → revise → test again (Part 1, Part 2) |
| Written decision, pinned summary | Similar purpose to **design rationale**: recording **why** a decision was made so others can understand it later (Part 2) |

---

## 11. Easy to Confuse

| Pair | How to tell them apart |
|---|---|
| Mental model vs Perception | **Believes / expects** how it works vs **notices / recognizes** what is shown |
| Attention vs Perception | **Focusing** on the relevant thing among many vs **noticing** it at all |
| Learning vs Reasoning | Skill built **over time** vs a **conclusion** drawn now from available info |
| Gulf of execution vs Gulf of evaluation | **Before**: what action do I take? vs **After**: what happened, did it meet my goal? |
| Fix for execution vs Fix for evaluation | **Clear labels, visible controls** vs **specific feedback** |
| Perceive vs Interpret vs Evaluate | **Notice** "Upload complete" vs **understand** the file arrived vs **check** it met the goal |
| Form an intention vs Specify the action | **Decide what** to do vs **plan the exact steps** |
| GOMS Operator vs Method | **One basic action** (a click) vs a **sequence** of operators |
| GOMS Method vs Selection rule | A **way** to do the task vs the **condition** for choosing a way |
| GOMS selection rule vs HTA plan | Picks **which method** vs gives **order, conditions, repeats** of subgoals |
| KLM P vs H | **Pointing** the cursor at a target vs moving the **hand** between devices |
| KLM M vs R | The **user** thinking vs the **system** making the user wait |
| 2K vs K | **Two** keystrokes (2 × 0.2) vs one keystroke |
| Fitts: bigger D/W vs smaller D/W | **Slower** vs **faster** |
| Fitts: D alone vs D/W | Only valid when W is the **same** vs use when **both change** |
| Synchronous vs Asynchronous | **Same time** (live chat) vs **different schedules** (email, posts) |
| Face-to-face vs Synchronous text | **Speech + gestures + facial cues** vs **live typed** chat |
| Quoted reply vs Anchored comment | Tied to a **message** vs tied to a **screen/control** |
| Pinned summary vs Anchored comment | **Team decision** easy to find vs **feedback** on an exact spot |
| Shared pointer vs Anchored comment | **During** a live call vs found **later** |
| Guided practice vs Help guide | **Learn** the feature now with help vs **later use** on your own |
| "Okay" vs Approval | **Ambiguous** vs **explicit confirmation** |

---

## Quick Check

```quiz
Q: A student expects a cart icon to open a list of the items they chose. Which concept is this?
* Mental model
- Perception
- Attention
- Selection rule
> A mental model is what the user believes about how the system works.

Q: A user expects a star icon to bookmark a page. Which HCI concept describes this expectation?
* Mental model
- Memory
- Gulf of evaluation
- Reasoning
> Practice Q1. The user has an expectation about what the star does.

Q: A red "Payment failed" warning is lost among several promo messages, and the user misses it. Which cognitive skill is involved?
* Attention
- Memory
- Learning
- Mental model
> Attention = focusing on relevant information, like a warning among several messages.

Q: A user sees a magnifying glass icon and recognizes it. Which concept is this?
* Perception
- Attention
- Memory
- Reasoning
> Perception = noticing or recognizing what is displayed.

Q: A student must remember an access code shown two screens earlier. Which cognitive skill is taxed?
* Memory
- Perception
- Attention
- Learning
> Practice Q2. Keeping or retrieving information is memory.

Q: What design change best reduces the memory demand in the access-code scenario?
* Display the code again where it is needed
- Add a timer so the user types faster
- Make the code longer and more secure
- Show a warning telling users to memorize the code
> Carry the code forward so the user doesn't have to recall it.

Q: After using the class portal for a month, a student finds the Submit button without searching. Which concept is this?
* Learning
- Reasoning
- Perception
- Mental model
> Learning builds skill through experience.

Q: The Submit button is grayed out, so a user concludes a required field must still be empty. Which concept is this?
* Reasoning
- Learning
- Attention
- Memory
> Reasoning uses available information to draw a conclusion or decide what to do.

Q: Which is the guide's definition of a mental model?
* What the user believes about how the system works
- Noticing or recognizing what is displayed
- Focusing on relevant information
- A sequence of operators
> Look for the words expects, believes, or assumes.

Q: Which definition matches perception?
* Noticing or recognizing what is displayed
- Keeping or retrieving information
- Building skill through experience
- Using information to decide what to do
> Keeping/retrieving = memory; skill over time = learning; deciding = reasoning.

Q: A user believes deleting an email removes it forever, but the app moves it to a Trash folder. The mismatch is in the user's:
* Mental model
- Attention
- Gulf of execution
- Operator
> The user's belief about how the system works doesn't match the system.

Q: What is the FIRST stage of Norman's action cycle?
* Form a goal
- Form an intention
- Specify the action
- Perceive the system state
> Goal → intention → specify → execute → perceive → interpret → evaluate.

Q: What is the LAST stage of Norman's action cycle?
* Evaluate the outcome against the goal
- Interpret the state
- Perceive the system state
- Execute the action
> The cycle ends by comparing the outcome to the original goal.

Q: Which stage comes right after "execute the action"?
* Perceive the system state
- Interpret the state
- Specify the action
- Evaluate the outcome against the goal
> After acting, the user first notices what the system shows.

Q: Which stage comes between "form an intention" and "execute the action"?
* Specify the action
- Perceive the system state
- Form a goal
- Interpret the state
> Intention → specify the action → execute the action.

Q: Which is the correct order of Norman's 7 stages?
* Goal, intention, specify, execute, perceive, interpret, evaluate
- Goal, specify, intention, execute, interpret, perceive, evaluate
- Intention, goal, execute, specify, perceive, evaluate, interpret
- Goal, intention, execute, specify, perceive, evaluate, interpret
> Memory trick: Good Ideas Start Easy, Please Interpret Everything.

Q: After uploading a report, the user notices the message "Upload complete." Which stage is this?
* Perceive the system state
- Interpret the state
- Evaluate the outcome against the goal
- Execute the action
> Noticing the message is perception.

Q: The user understands from "Upload complete" that the file reached the system. Which stage is this?
* Interpret the state
- Perceive the system state
- Evaluate the outcome against the goal
- Specify the action
> Understanding what the message means is interpretation.

Q: The user then checks whether the assignment itself was actually submitted. Which stage is this?
* Evaluate the outcome against the goal
- Interpret the state
- Perceive the system state
- Form an intention
> The guide's order: perception, interpretation, then evaluation.

Q: Which question describes the gulf of execution?
* Can users figure out what action to take?
- Can users tell what happened?
- Can users remember the code?
- Can users select a target quickly?
> Execution = before/during the action.

Q: Which question describes the gulf of evaluation?
* Can users tell what happened and whether it met their goal?
- Can users figure out what action to take?
- Can users find the control on screen?
- Can users type faster with a shortcut?
> Evaluation = after the action.

Q: A class portal uses a button labeled "Next" to finalize a topic reservation. Students can't predict which button finalizes it. Which gulf is this?
* Gulf of execution
- Gulf of evaluation
- Formality gap
- Memory gap
> The problem is before the action: what should I click?

Q: After clicking, students see the dashboard with no status message. Which gulf is this?
* Gulf of evaluation
- Gulf of execution
- Selection rule
- Attention gap
> The problem is after the action: did it work?

Q: Which change best narrows the gulf of execution in the "Next" button scenario?
* Rename the button "Confirm Topic Reservation"
- Show "Topic reserved" after confirming
- Add a loading animation
- Email the student a week later
> Clear labels help users choose the intended action. Showing "Topic reserved" fixes evaluation instead.

Q: Which change best narrows the gulf of evaluation in the same scenario?
* Show "Topic reserved" with the topic name after confirmation
- Rename the button "Confirm Topic Reservation"
- Make the button larger
- Move the button closer to the cursor
> Specific feedback helps users interpret the outcome.

Q: A user clicks Save, nothing visible changes, and they click it five more times. Which gulf is wide?
* Gulf of evaluation
- Gulf of execution
- Gulf of memory
- Gulf of attention
> They can't tell what happened after acting.

Q: The "Change password" option is hidden inside an unlabeled menu, so users don't know how to start. Which gulf is wide?
* Gulf of execution
- Gulf of evaluation
- Asynchronous gap
- Formality gap
> Visible, labeled controls help users figure out what action to take.

Q: According to the guide, what generally helps with the gulf of execution?
* Clear labels and visible controls
- Specific feedback after the action
- A pinned summary
- A shorter D/W ratio
> Feedback is the fix for the gulf of evaluation.

Q: To test outcome feedback, what should you ask users?
* What happened after acting, and which on-screen evidence supports their answer
- How fast they can type their name
- Which color they like best
- Whether they read the user manual
> If users can't point to on-screen evidence, the feedback is weak.

Q: In GOMS, what are "operators"?
* Basic actions such as clicks or keystrokes
- Sequences of actions
- Conditions for choosing a method
- What the user wants to achieve
> Operator = one basic action.

Q: In GOMS, what are "methods"?
* Sequences of operators
- Basic actions such as clicks
- Conditions for choosing between options
- Smaller subgoals with a plan
> A method is a whole way of doing the task.

Q: In GOMS, what are "selection rules"?
* Conditions for choosing methods
- Sequences of operators
- Basic keystrokes
- The order of Norman's stages
> Usually an if/otherwise sentence.

Q: What does GOMS stand for?
* Goals, Operators, Methods, Selection rules
- Goals, Options, Measures, Systems
- Gulfs, Operators, Models, Selection rules
- Goals, Outcomes, Methods, Standards
> G-O-M-S.

Q: "Search by record number when it is known. Otherwise, browse by year." In GOMS, this sentence is a:
* Selection rule
- Method
- Operator
- Goal
> It is the condition for choosing between the two methods.

Q: In the find-a-record example, "search by record number" and "browse by year" are:
* Methods
- Operators
- Selection rules
- Goals
> They are two different sequences of operators.

Q: A student can locate a library book by scanning its barcode or typing its title. In GOMS, "type a character" is:
* An operator
- A method
- A selection rule
- A goal
> Practice Q3. One keystroke is a basic action.

Q: In the library book example, what is the selection rule?
* Scan if the barcode is available; otherwise, search by title
- Locate the book
- Type a character
- Scan the barcode and search by title
> The rule chooses between the two methods.

Q: In the library book example, what is the goal?
* Locate the book
- Scan the barcode
- Type the title
- Press Enter
> The goal is what the user wants to achieve.

Q: Hierarchical Task Analysis (HTA) breaks a goal into:
* Smaller subgoals
- Operators and keystroke times
- Distance and width
- Synchronous and asynchronous messages
> A plan then says how the subgoals are done.

Q: In HTA, what does a plan state?
* Which steps happen, in what order, and under what conditions
- How long each keystroke takes
- Which method a user prefers
- Who owns the revision and the deadline
> Plans cover order, conditions, and repeats.

Q: "If no slot fits, choose another date and review again." In HTA, this sentence is part of the:
* Plan
- Operator
- Selection rule
- Method time
> It states a condition and a repeat.

Q: To book an adviser, the selected time becomes unavailable. What should the HTA plan say?
* Choose another time and repeat the review
- Confirm the booking anyway
- Cancel the whole task
- Skip the review and confirm
> Practice Q6. Confirm only once the slot is available and details are correct.

Q: In the reserve-a-room HTA, when does the user confirm?
* Once a suitable slot is selected
- Before selecting a date
- Right after selecting any date
- Before reviewing the slots
> Select date → review slots → (repeat if none fit) → confirm.

Q: Which task model uses a "plan" to describe the order and conditions of subgoals?
* Hierarchical Task Analysis
- GOMS
- Keystroke-Level Model
- Fitts's law
> GOMS uses selection rules to choose methods instead.

Q: What does the Keystroke-Level Model estimate?
* How long a practiced user takes to perform a routine task
- How many errors a new user makes
- How satisfied users feel
- Which target is wider
> KLM predicts time for skilled, routine work.

Q: How do you compute a KLM time?
* Multiply each operator's time by its count and add
- Add each operator's time once, ignoring counts
- Divide distance by width
- Multiply all the operator times together
> 2K means 2 × K.

Q: In KLM, what does K stand for?
* Keystroke or button press
- Keyboard homing
- Knowledge
- Key mental step
> A mouse click is also a button press (K).

Q: In KLM, what does P stand for?
* Pointing to a target
- Pressing a key
- Planning the action
- Pausing for the system
> P = moving the pointer onto a target.

Q: In KLM, what does H stand for?
* Moving the hand between input devices
- Holding a button down
- Help lookup time
- Hovering over a target
> Example: hand from mouse to keyboard.

Q: In KLM, what does M stand for?
* Mental preparation
- Mouse movement
- Method selection
- Memory retrieval from another screen
> M = the user getting ready to act.

Q: In KLM, what does R stand for?
* System response time when the user must wait
- Reading time
- Reasoning
- Repeating a keystroke
> Include R only when the user must wait.

Q: A user moves their hand from the mouse to the keyboard to start typing. Which KLM operator is this?
* H
- P
- K
- M
> H = homing between input devices.

Q: A user pauses to decide which menu to open. Which KLM operator is this?
* M
- R
- P
- H
> M is the user thinking. R is the system making the user wait.

Q: A user waits for a page to finish loading before clicking again. Which KLM operator is this?
* R
- M
- H
- K
> R = system response time when the user must wait.

Q: Using M = 1.2 s, P = 0.8 s, K = 0.2 s, R = 0.3 s, what is M + P + 2K + R?
* 2.7 s
- 2.5 s
- 2.9 s
- 3.1 s
> 1.2 + 0.8 + 2(0.2) + 0.3 = 1.2 + 0.8 + 0.4 + 0.3 = 2.7 s.

Q: Using M = 1.2 s, H = 0.4 s, K = 0.2 s, what is M + H + 2K?
* 2.0 s
- 1.8 s
- 2.2 s
- 1.6 s
> 1.2 + 0.4 + 2(0.2) = 1.2 + 0.4 + 0.4 = 2.0 s.

Q: Method A (M + P + 2K + R) takes 2.7 s and Method B (M + H + 2K) takes 2.0 s. Which is faster, and by how much?
* Method B, by 0.7 s
- Method A, by 0.7 s
- Method B, by 0.5 s
- They take the same time
> 2.7 − 2.0 = 0.7 s.

Q: Using M = 1.0 s, P = 0.7 s, K = 0.2 s, R = 0.4 s, what is M + P + 2K + R?
* 2.5 s
- 2.3 s
- 2.1 s
- 2.7 s
> 1.0 + 0.7 + 2(0.2) + 0.4 = 1.0 + 0.7 + 0.4 + 0.4 = 2.5 s.

Q: Using M = 1.0 s, H = 0.3 s, K = 0.2 s, what is M + H + 3K (no wait)?
* 1.9 s
- 1.5 s
- 2.3 s
- 1.7 s
> 1.0 + 0.3 + 3(0.2) = 1.0 + 0.3 + 0.6 = 1.9 s. No wait means no R.

Q: Practice Q4: M + P + 2K + R = 2.5 s and M + H + 3K = 1.9 s. Which is faster, and by how much?
* The second method, by 0.6 s
- The first method, by 0.6 s
- The second method, by 0.4 s
- The second method, by 1.0 s
> 2.5 − 1.9 = 0.6 s.

Q: Using M = 1.2 s and K = 0.2 s, how long does M + 4K (typing a 4-digit PIN) take?
* 2.0 s
- 1.4 s
- 2.4 s
- 1.8 s
> 1.2 + 4(0.2) = 1.2 + 0.8 = 2.0 s.

Q: Using M = 1.2 s, P = 0.8 s, K = 0.2 s, how long does 2M + 3P + 3K take?
* 5.4 s
- 2.2 s
- 4.6 s
- 6.0 s
> 2(1.2) + 3(0.8) + 3(0.2) = 2.4 + 2.4 + 0.6 = 5.4 s.

Q: Using H = 0.4 s, M = 1.2 s, P = 0.8 s, K = 0.2 s, R = 0.3 s, what is H + M + P + K + R?
* 2.9 s
- 2.5 s
- 3.3 s
- 2.6 s
> 0.4 + 1.2 + 0.8 + 0.2 + 0.3 = 2.9 s.

Q: Clicking a button takes M + P + K. A keyboard shortcut takes M + 3K. With M = 1.2 s, P = 0.8 s, K = 0.2 s, which is faster and by how much?
* The shortcut, by 0.4 s
- The button, by 0.4 s
- The shortcut, by 0.6 s
- They take the same time
> Button = 1.2 + 0.8 + 0.2 = 2.2 s. Shortcut = 1.2 + 0.6 = 1.8 s. 2.2 − 1.8 = 0.4 s.

Q: A student computed M + P + 2K + R as 1.2 + 0.8 + 0.2 + 0.3 = 2.5 s. What mistake did they make?
* They did not multiply K by its count of 2
- They should have left out M
- They should have divided by the number of operators
- They added R when there was no wait
> 2K = 2 × 0.2 = 0.4, so the correct total is 2.7 s.

Q: According to Fitts's law, holding other conditions constant, which targets are generally faster to select?
* Closer targets, or targets with a larger selectable width in the direction of movement
- Farther targets with smaller width
- Targets with brighter colors
- Targets that need more keystrokes
> Smaller distance or bigger width = faster.

Q: When both distance and width change, what should you compare under Fitts's law?
* Distance divided by width (D/W)
- Width divided by distance, choosing the smaller
- Distance alone
- Width alone
> Compare D/W under equivalent conditions.

Q: Under Fitts's law, a smaller D/W means the target is predicted to be:
* Faster to select
- Slower to select
- Harder to see
- Exactly the same speed
> Smaller D/W = predicted faster.

Q: Button A has D = 150 px and W = 50 px. What is its D/W?
* 3
- 4
- 2
- 5
> 150 ÷ 50 = 3.

Q: Button A: D = 150 px, W = 50 px. Button B: D = 100 px, W = 25 px. Which is predicted to be faster?
* Button A
- Button B
- They are equal
- Can't tell without color
> A = 150 ÷ 50 = 3. B = 100 ÷ 25 = 4. Smaller D/W wins.

Q: Target A is 144 px away and 48 px wide. Target B is 100 px away and 20 px wide. What is B's D/W?
* 5
- 3
- 4
- 6
> 100 ÷ 20 = 5.

Q: Target A: 144 px away, 48 px wide. Target B: 100 px away, 20 px wide. Which is predicted to be faster?
* Target A
- Target B
- They are equal
- Target B, because it is closer
> Practice Q5. A = 144 ÷ 48 = 3, B = 100 ÷ 20 = 5.

Q: Target A: D = 240 px, W = 60 px. Target B: D = 90 px, W = 15 px. Which is predicted to be faster?
* Target A, even though it is farther
- Target B, because it is closer
- They are equal
- Neither, because widths differ
> A = 240 ÷ 60 = 4. B = 90 ÷ 15 = 6. Never compare D alone when W changes.

Q: Target A: D = 180 px, W = 30 px. Target B: D = 160 px, W = 40 px. Which is predicted to be faster?
* Target B
- Target A
- They are equal
- Can't be compared
> A = 180 ÷ 30 = 6. B = 160 ÷ 40 = 4.

Q: A button is 160 px away. Its width is increased from 20 px to 40 px. What happens to D/W?
* It drops from 8 to 4, so the button is predicted to be faster to select
- It rises from 4 to 8, so it is slower
- It stays at 8
- It drops from 8 to 2
> 160 ÷ 20 = 8; 160 ÷ 40 = 4.

Q: In Fitts's law, the target's width that matters is the width:
* In the direction of movement
- Of the whole screen
- Of the text label only
- Perpendicular to the movement
> The guide says "larger selectable width in the direction of movement."

Q: Teammates work on different schedules and need time to reply. Which communication fits best?
* Asynchronous communication (email or discussion posts)
- Synchronous text
- Face-to-face discussion
- Shared pointer
> Asynchronous = not at the same time.

Q: All teammates are online at the same time and need quick responses. Which communication fits best?
* Synchronous text (live chat)
- Asynchronous email
- Pinned summary
- Help guide
> Synchronous = same time.

Q: Which communication allows immediate clarification using speech, pointing, gestures, and facial expressions?
* Face-to-face discussion
- Synchronous text
- Asynchronous communication
- Quoted reply
> Only face-to-face carries all those cues.

Q: In a busy group chat, Ana wants her "Yes" to clearly answer one specific earlier message. Which feature should she use?
* Quoted reply
- Pinned summary
- Anchored comment
- Shared pointer
> A quoted reply links a reply to the specific message it answers.

Q: The team agreed on a final decision and wants everyone to find it easily later. Which feature fits?
* Pinned summary
- Quoted reply
- Shared pointer
- Guided practice
> A pinned summary makes an agreed decision easy to find later.

Q: During a live call, a teammate wants to show exactly which control she means. Which feature fits?
* Shared pointer
- Anchored comment
- Pinned summary
- Asynchronous post
> Shared pointer = live discussion.

Q: Which feature keeps feedback attached to the exact screen or control in the current version?
* Anchored comment
- Quoted reply
- Pinned summary
- Synchronous text
> Anchored = tied to one exact place in the design.

Q: A teammate has never used screen sharing. What helps them learn it, and what supports later use?
* Guided practice, plus a short help guide
- A pinned summary, plus a quoted reply
- A shared pointer, plus an anchored comment
- Asynchronous email only
> Guided practice teaches the unfamiliar feature; the help guide supports later use.

Q: Teammates coordinate their work toward a shared goal, such as revising and testing a prototype. This is:
* Collaboration
- Asynchronous communication
- Guided practice
- A quoted reply
> Collaboration = working together toward one goal.

Q: What feature identifies an icon during a live call, and what lets an absent teammate find the same icon later?
* Shared pointer during the call; anchored comment on the icon in the current version
- Anchored comment during the call; shared pointer later
- Quoted reply during the call; pinned summary later
- Face-to-face during the call; email later
> Practice Q8. Live = shared pointer. Later = anchored comment.

Q: A teammate reads "Okay" in a project chat and assumes a design change was approved. What should the team do?
* Ask for explicit confirmation, e.g. "Do you approve this change, or should we revise it first?"
- Treat "Okay" as final approval
- Start revising without telling anyone
- Delete the message
> Practice Q7. Short messages can be ambiguous.

Q: Two teammates edited different copies of the prototype and disagree on a change. What does the guide recommend?
* A brief live discussion to settle the change and confirm which file version to use
- Each keeps editing their own copy
- A long asynchronous email thread
- A vote by anchored comments only
> Settle disputes live, then confirm the one working version.

Q: Which written decision gives an absent teammate enough information to act?
* "Use Campus Map v3. On Building Details, move the Accessible Entrance button above the map. Sam will do it by Friday 5 p.m."
- "Fix the map soon."
- "Sam, move the button."
- "Use v3. Make it better by Friday."
> It has all five: version, screen, revision, owner, deadline.

Q: What five things should a written team decision include?
* Current version, affected screen or control, required revision, owner, deadline
- Goal, operators, methods, selection rules, plan
- Distance, width, time, count, total
- Goal, intention, action, perception, evaluation
> Memory trick: Very Smart Reviewers Own Deadlines.

Q: In the team revision essay, which feature ties feedback to the exact place being revised?
* Anchored comment
- Pinned summary
- Quoted reply
- Synchronous text
> The guide's sample anchors a comment to the Accessible Entrance button in v3.

Q: What must a good usability (gulfs) essay include?
* Name each gulf, link it to before or after the action, propose a specific change for each, and explain how each helps
- Name one gulf and give a general tip
- Only the KLM time of each method
- A follow-up message with owner and deadline
> The owner/deadline message belongs to the team revision essay.

Q: In a usability essay, the gulf of execution is connected to the problem that happens:
* Before the action
- After the action
- During system response time only
- Only when the user is absent
> Execution = before; evaluation = after.

Q: Showing password rules right beside the password field mainly reduces the load on which cognitive skill?
* Memory
- Attention
- Perception
- Learning
> Same idea as Shneiderman's "reduce short-term memory load" from the midterm.

Q: In the midterm, GOMS was introduced as which kind of evaluation?
* Model-based evaluation
- Heuristic evaluation
- Think aloud
- Field study
> GOMS estimates skilled performance without users.

Q: Good design makes the user's mental model match the designer's model. Through what do they "talk"?
* The system image
- The shared pointer
- The pinned summary
- The selection rule
> Midterm link: designer's model → system image → user's model.
```
