---
title: "Indistinquisibility Argument"
---

# Comp 3170 Study

## Indistinquishability Argument
By Cubes Endurance

---
## Presentor Reminder

Hey you 🫵🏼 (Presentor)

Press `s` to see speakers notes
Press `b` to pause or blank presentation
Hold down the `alt` key on your keyboard and click on any element

---

## What is it?

Proving a premise is incorrect. Like a version of proof by contraction.
---

## What the three things you need to prove?

To keep it simple, assume a constructed input. 

Like **HW1 Q1** or **HW1 Q2**

Notes:

Explain that for an adversirial construction there's one more step we'll discuss a bit later but not to worry

-v-
## Three Things
1. `x'` is a valid input
2. `x` and `x'` are indistinquishable to `A`
3. `x` and `x'` have different outputs

Notes:

Because we set the input up ahead of time. `x` is like 'compile time' checked. So we only need to prove `x'` is still a valid construction.

---

## x' is a Valid Input

The first thing is we need to argue that the construction of `x'` by copying `x` and changing something still matches the requirements of input. 

Usually this is done in the form of 

```
1. x' is a valid input. [Action taken] still maintains [requirements]
```

So for example looking at HW1 P1 we are constructing the array. This is the **Parity Problem**.  So the only requirement would be the array stays the same time. 

We don't have to define the bits themselves, because there are no restrictions. Furthermore, in these HW problems, it's assumed we can't get an array with integer. 

Because they explicity say **bit array**

-v-
## Source

This references HW1 P1

---

## x' is a Valid Input Cont.

How would you construct this first fact?

-v-
```
1. x' is a valid input. Flipping a bit still maintains an array of length n; 
```

or 
```
1. x` is a valid input. Flipping a bit still maintains an array of length n; there is no additional promise to satisfy 
```

---

## Roadmap 1 

Three things we need to prove

1. `x'` is a valid input
2. `x` and `x'` are indistinquishable to `A` << Here Next
3. `x` and `x'` have different outputs

---

## x and x' are indistinquishable 

What does this mean?

-v-

## Generally

Means that in your proof, with the conditions you've created. The algorithm can't tell the difference.

This often gets conflated as one step with `x` and `x'` are have different outputs

Notes: 

It's important to prove that A behaves the same way with `x` and `x'`
---

## x and x` are indistinquishable Cont.

So in this case. In **HW1 Q1** we defined `x'` from `x` with the following words

```
Suppose that A halts on some input x without probing some position j. 
```

We don't need to know what position/index `j` is.

Just that whatever random sequence of jumping or probing, there is a position `j` that is unprobed. 

Why can we get away with constructed inputs? 

-v-
## Good Question

Because in this case, 
Parity problem does something with the array in a deterministic manner. 

> So since Constructed Argument was the only tool we had in our toolbelt when we learned it, that's what we did

I remember later on the professor saying that the algorithm is deterministic but any kind. But A would be the same determinism both times. 

Since the choices it would make on any discovered entry, would be the exact same.

Because we're proving indisinquisibility between `x` and `x'` the behaviour would be the same.

-v-

Technically you could construct a version using adversarial argument.
---

## x and x` are indistinquishable Cont. 2

The more general way would be 

2. `x` and `x'` are indistinquishable to `A`. The array _only differs_ at [point] and `A` never probes [point]. Thus they agree at every position in that execution and are indistinquishable to `A`

-v-

I view this as sort of logical boiler plate. Where it's important to be able to define these logical statements. Since we aren't deep, these feel self obvious, but much like learning a language, there will be times where the defaults (or we assume are defaults) aren't good. 

Math is about being explicit. 

## Roadmap 2

Three things we need to prove

1. `x'` is a valid input
2. `x` and `x'` are indistinquishable to `A` 
3. `x` and `x'` have different outputs << Here Next

---

## x and x' have different outputs

Just because we showed there being two inputs, that input could be not enough to change how `A` responds. 

We need to show **explicitly** that 
1. The difference between `x` and `x'` should cause a change
2. In this case it did not 

---

## x and x' have different outputs Cont.

How would you write this?

-v-

Using **HW1 Q1**

3. `x` and `x'` have different outputs. If x[j] = 0, the flip increases number of ones by 1; if x[j] = 1, it decreases that number by 1. _Either change reverses whether the number of ones is even or odd. ie `x` and `x'` have different outputs.

---

## x and x' have different outputs Cont. 2

More generally 

3. `x` and `x'` have different outputs. If [condition], then [change that happens]; [other condition], then [change that happens]. [Argue that any of the changes changes how A outputs]

---

## Wrapping up

Just because we proved all three lines. 

1. `x'` is a valid input
2. `x` and `x'` are indistinquishable to `A` 
3. `x` and `x'` have different outputs 

We need to be explicit in tying it all together. 

-v-
In conclusion, since `x` and `x'` are indistinquishable to `A`, the output of `A` is the same on `x` and `x'`, ie `A(x) = A(x')`. However, as we noted, `x` and `x'` have different outputs. **It follows that `A` is incorrect on at least one of `x` and `x'` **

### Whu it the last line written that way?

-v-

Math is about keeping your claim as flexibile as possible. There may be scenerio's where `A(x)` and `A(x')` are incorrect on both. So there are different kinds of `brokenness` that can occur. 

So in this case, generally saying because of `assumed assumption` (which we proved incorrect), it causes `condition that should be different` to be `treated the same`. Meaning the `assummed assumption` is `incorrect assumption`.

This is used to help prove a lower bounds and 'squash' the worst case runtime.

---


