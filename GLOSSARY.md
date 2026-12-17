# Liht

A personal training log for one person. You plan sessions, record what you actually lift, and see how you progress. There are no social features.

## Training

**Exercise**:
A named movement that can be performed and logged, such as Barbell Bench Press. Every **Exercise** has exactly one **Exercise Kind**.
_Avoid_: Movement, lift, activity

**Custom Exercise**:
An **Exercise** the user created, as opposed to one from the built-in library.
_Avoid_: User exercise, personal exercise

**Exercise Kind**:
What a **Set** of an **Exercise** records: weight × reps, bodyweight reps, weighted bodyweight, assisted bodyweight, duration, or distance + duration. An **Exercise**'s kind never changes once it has **Sets**.
_Avoid_: Exercise type, tracking mode, measurement

**Routine**:
A reusable plan: an ordered list of **Exercises** with target **Sets**. Performing a **Routine** never changes it unless the user explicitly saves changes back.
_Avoid_: Template, plan, program

**Workout**:
One session that was actually performed, with a start and an end, containing the **Sets** done. It may be started from a **Routine**, in which case it begins as a copy of that plan.
_Avoid_: Session, training, log

**Active Workout**:
The one **Workout** that has started and not yet finished. At most one exists at a time.
_Avoid_: Current workout, live session, ongoing workout

**Set**:
One logged effort of an **Exercise** within a **Workout**. Its fields depend on the **Exercise Kind**, and it has one **Set Type**.
_Avoid_: Rep, entry

**Set Type**:
The role a **Set** plays: warm-up, normal, drop, or failure. Warm-up **Sets** are excluded from **Personal Records** and **Volume**.
_Avoid_: Set kind, set tag

**Previous**:
The **Set** in the same position of the same **Exercise** in the most recent earlier **Workout** that contained that **Exercise**, whatever **Routine** it came from.
_Avoid_: Last time, history

## Progress

**Volume**:
Weight × reps summed over the non-warm-up **Sets** in question.
_Avoid_: Tonnage, load

**Estimated 1RM**:
The heaviest single repetition a **Set** implies, calculated with the Epley formula.
_Avoid_: e1RM, max, one-rep max

**Personal Record**:
The best result ever achieved for an **Exercise** in one of these categories: heaviest weight, best **Estimated 1RM**, best single-**Set** **Volume**, or heaviest weight at a given rep count from 1 to 12. Only non-warm-up **Sets** qualify, imported history included.
_Avoid_: PR, PB, best
