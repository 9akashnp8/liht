# Liht

A personal training log for one person. You plan sessions, record what you actually lift, and see how you progress. There are no social features.

## Training

**Exercise**:
A named movement that can be performed and logged, such as Barbell Bench Press.
_Avoid_: Movement, lift, activity

**Routine**:
A reusable plan: an ordered list of **Exercises** with target **Sets**. Performing a **Routine** never changes it unless the user explicitly saves changes back.
_Avoid_: Template, plan, program

**Workout**:
One session that was actually performed, with a start and an end, containing the **Sets** done. It may be started from a **Routine**, in which case it begins as a copy of that plan.
_Avoid_: Session, training, log

**Set**:
One logged effort of an **Exercise** within a **Workout**, recorded as weight × reps, or as time and/or distance.
_Avoid_: Rep, entry
